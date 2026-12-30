# Somalier

Somalier compares genome sketches to check sample identity, estimate relatedness and flag possible contamination.

> If you use TAFFISH in your research, please [cite the TAFFISH paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `somalier` · `0.3.7-r1` · [Upstream](https://github.com/brentp/somalier) · [TAFFISH Hub](https://taffish.github.io/en/apps/somalier/0.3.7-r1/)

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Somalier 0.3.7 provides `somalier` for compact sample sketches, relatedness checks and static reports. The `somalier-resources` helper can download the fixed 1000 Genomes ancestry reference or import authorized local sites files. When `--sites` is omitted, `relate` warns and reports homozygous counts for alphabetically ordered alleles A and B. A file with an incompatible site count can be rejected.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install somalier 0.3.7-r1
```

## Data and Databases

<details>
<summary>Resources, Databases, and Platform</summary>

#### Fixed 1KG ancestry reference

The explicit resource ID 1kg-3479773 pins
[Zenodo 3479773](https://doi.org/10.5281/zenodo.3479773), dataset v0.2.3:
2,504 sketches, 82,856,769 compressed bytes and 533,870,328 expanded bytes.
SHA256: b2b7959cfd6d37d1ac7a96e03aeb13707cfe84e5c3a208329220712a935c5a1e.
The official MD5 is 25c62e15fe71d44fbb525a8648ff3ec2. The record explicitly
licenses the dataset CC-BY-4.0; credit Brent Pedersen and the dataset DOI.
It is not licensed under the app's Apache-2.0 or assumed software MIT.

```sh
root="$HOME/.local/share/taffish/resources/somalier"
mkdir -p "$root"
TAFFISH_CONTAINER_BACKEND=docker TAFFISH_SOMALIER_RESOURCE_INSTALL_ROOT="$root" \
  taf-somalier somalier-resources install --resource 1kg-3479773 \
  --resource-root /resource-install --dry-run
# Remove --dry-run to explicitly download/install.
```

Use backend=podman or apptainer for the same installed-wrapper command.
An administrator may instead create /usr/local/share/taffish/resources/somalier
(or /opt/taffish/resources/somalier) and run installation once as its owner.
Ordinary users subsequently need no sudo, network or write access. This is a
site-local reuse contract, not authorization to redistribute unrelated data.
All site parent directories must allow ordinary-user traversal (normally 0755);
the installer does not change permissions of pre-existing host parents.

The TAFFISH resource installer serializes each resource with a private lock, checks free space
(archive + expanded data + 64 MiB reserve), caches/resumes downloads with finite
retries, checks exact bytes/SHA256, rejects unsafe tar members, and stages inside its own private lock directory on the
destination filesystem before atomic no-replace promotion. INT/TERM remove only
that transaction-owned lock/staging (inode checked); pre-existing staging, foreign
locks, occupied targets and library-external symlink targets are never removed.
Download caches must be owned, physical mode-0700 directories; partials must be
regular non-linked files. Zero-byte and partial downloads can be resumed. Directories/files become
0755/0644. resource.json, SHA256SUMS and READY record identity and all members.
Existing installations are fully verified, never blindly skipped or overwritten.
There is no in-place --force: use a fresh parent/identity for a successor.
A corrupt cache or stale lock fails closed with its exact path; inspect ownership
and remove only that named cache/lock after confirming no active installer.
Partial downloads remain hidden in .downloads, never as a prepared resource.
--source can import the exact downloaded archive offline using the same checks.

Select and consume the prepared resource explicitly:

```sh
TAFFISH_SOMALIER_RESOURCE_ID=1kg-3479773 taf-somalier somalier ancestry \
  --labels /opt/somalier/share/ancestry-labels-1kg.tsv --output-prefix ancestry \
  '/somalier-resource/1kg-somalier/*.somalier' ++ query-sketches/*.somalier
```

The upstream guide recommends matching standard GRCh37/hg38 sites. RNA-focused
sites are not interchangeable. Do not infer suitability for other organisms,
panels or populations from the reference's availability.

#### Sites: authorized local input and sharing

The upstream [release](https://github.com/brentp/somalier/releases/tag/v0.3.7)
links six fixed sites files. Their attachment pages and VCF headers do not
state a separate data license; software MIT is not assumed to cover attachments.
Automatic redistribution/download of those attachments is therefore not added.
Obtain permission appropriate to your use/sharing, or use your own authorized
sites produced with find-sites. This is a concrete license boundary, not a
blanket exemption because assemblies are selectable.

| Member | Official file | SHA256 |
| --- | --- | --- |
| hg19 | [265208 bytes](https://github.com/brentp/somalier/files/3412453/sites.hg19.vcf.gz) | 66655f4b1a93d9f474a3dd3d251c11f3d897981fb45f1355538dd807a63ba49a |
| GRCh37 | [255634 bytes](https://github.com/brentp/somalier/files/3412455/sites.GRCh37.vcf.gz) | 4ca35db90deb4b0e99838c9ef4d48657384b5e0e962476a90e70e039dd38c64d |
| hg38 chr | [265818 bytes](https://github.com/brentp/somalier/files/3412456/sites.hg38.vcf.gz) | d1a853b8bb2e5f1a520bc67c8303be699543d225d785bce51e8335a2420489b5 |
| hg38 no chr | [258239 bytes](https://github.com/brentp/somalier/files/3412454/sites.hg38.nochr.vcf.gz) | 297d938350eb3b41c3024b657bd8e96a5d85364251ffa5740f64c5d6baeb1343 |
| hg38 RNA | [266638 bytes](https://github.com/brentp/somalier/files/4566475/sites.hg38.rna.vcf.gz) | 901cb1c396460a94a69b21f7f20e51fd2d74ed33ee0857343784bc123f4aa0fa |
| CHM13v2 T2T | [320726 bytes](https://github.com/brentp/somalier/files/9954286/sites.chm13v2.T2T.vcf.gz) | b9d93b878966c9affce67a69274b2ba7965a6328bee7532cd4c9dd8ece32bebc |

Local import requires an explicit local-* identity, source checksum and a
license/authorization note. The note records your authorization; it grants none:

```sh
TAFFISH_SOMALIER_RESOURCE_INSTALL_ROOT="$root" taf-somalier somalier-resources \
  install --resource local-my-sites-v1 --resource-root /resource-install \
  --source sites.vcf.gz --sha256 YOUR_VERIFIED_SHA256 \
  --license-note '"Your actual permission and attribution"'
TAFFISH_SOMALIER_RESOURCE_ID=local-my-sites-v1 taf-somalier somalier extract \
  --sites /somalier-resource/sites.vcf.gz --fasta reference.fa \
  --out-dir sketches sample.bam
```

Uncompressed imported files are named sites.vcf. No helper chooses an assembly
or silently falls back to another panel. Corresponding genomic sites across
assemblies may be comparable after extraction, but the RNA set uses different
coordinates; reference/contig naming must match during extraction.

#### Discovery and backend capability matrix

Native platforms remain linux/amd64 and linux/arm64; neither is emulation.
For a selected RESOURCE_ID, precedence is explicit RESOURCE_PATH, personal
~/.local/share/taffish/resources/somalier/ID (or TAFFISH_USER_HOME/resources/somalier/ID), TAFFISH_SYSTEM_HOME/resources/somalier/ID
when configured, /usr/local/share/taffish/resources/somalier/ID, then
/opt/taffish/resources/somalier/ID. The wrapper checks READY, the receipt schema
and every listed file checksum, exact file inventory, absence of member symlinks,
and the selected ID against the receipt. It resolves root symlinks to the physical
directory and binds it read-only at /somalier-resource. A selected missing,
corrupt, extra-member or ID-mismatched root fails closed. The host and container use the same frozen validator, including member count,
fixed-catalog/local-payload identity and directory inventory. For 1KG the exact
2,504 names and hashes must match the pinned archive, even if an installed
inventory was rewritten. Authorized local panels must contain a readable
VCF 4.x header and actual loci; this does not verify assembly or scientific fit. Automatic validation
requires host Python 3 (standard library only, isolated mode); without it, disable
discovery, verify the root using the container helper and use the manual bind below.
Broken high-priority root links fail closed rather than falling through.
RESOURCE_AUTO_MOUNT=0 disables discovery. Only one selected unit is mounted per
run; sites extraction and ancestry are separate commands. Explicit upstream
paths remain supported. Resource physical paths must use letters, digits, _, .,
/, + or -; use a safe physical directory when backend argument parsing requires it.

All variables above have prefix TAFFISH_SOMALIER_, e.g.
TAFFISH_SOMALIER_RESOURCE_PATH=/srv/references/somalier/1kg-3479773.
Set RESOURCE_INSTALL_ROOT only during installation: it binds a writable parent
to /resource-install and deliberately takes precedence over read-only discovery.

| Capability | Docker | Podman | Apptainer |
| --- | --- | --- | --- |
| CLI / static HTML generation | same wrapper commands | same wrapper commands | same wrapper commands |
| Managed installation/reuse | RESOURCE_INSTALL_ROOT / RESOURCE_ID / RESOURCE_PATH | same | same |
| Output ownership | calling UID/GID | keep-id and calling UID/GID | calling ordinary user |
| Manual read-only fallback | TAFFISH_DOCKER_RUN_ARGS="-v /safe/root:/somalier-resource:ro" | TAFFISH_PODMAN_RUN_ARGS="-v /safe/root:/somalier-resource:ro" | TAFFISH_APPTAINER_RUN_ARGS="--bind /safe/root:/somalier-resource:ro" |

Use TAFFISH_CONTAINER_BACKEND=docker, podman or apptainer. For manual fallback,
set TAFFISH_SOMALIER_RESOURCE_AUTO_MOUNT=0, verify the prepared root separately,
then invoke the same analysis command. Docker/Podman VM file-sharing must expose
the physical host path. Apptainer requires native Linux and site permissions.
Application-required binds/UID args are in main.taf, not repeated global policy.

</details>

## Quick Start

Use indexed `sample.bam` and `GRCh38.fa` with matching sites. Reserve a fresh output directory.

```sh
taf-somalier-v0.3.7-r1 somalier extract --sites sites.hg38.vcf.gz --fasta GRCh38.fa  --out-dir sketches sample.bam
```

Find the sample sketch in `sketches/`.

## Usage

Use the explicit executable before Somalier subcommands:

```sh
taf-somalier -- --help
taf-somalier somalier extract --help
taf-somalier somalier extract --sites sites.hg38.vcf.gz --fasta GRCh38.fa \
  --out-dir sketches sample.bam
taf-somalier somalier relate --sites sites.hg38.vcf.gz --ped cohort.fam \
  --output-prefix cohort sketches/*.somalier
taf-somalier somalier contamination --sites sites.hg38.vcf.gz \
  --output contamination sketches/*.somalier
taf-somalier somalier AB_plot --sites sites.hg38.vcf.gz \
  --output ab.html sketches/*.somalier
```

### Command Mode

taf-somalier --help/--version are wrapper metadata. Somalier itself reports
its version in --help, not --version. Bare subcommands can be interpreted as
container executables; use taf-somalier somalier COMMAND, including after --.
For many sketches, relate accepts a file ending in .list with one path per line.
Use explicit sample prefixes to avoid sample-name collisions.

Always pass the matching sites VCF to relate, including with a .list input:
`taf-somalier somalier relate --sites sites.vcf.gz sketches.list`.
Without --sites the upstream command warns and still reports alphabetical A/B
counts, not correctly oriented REF/ALT homozygous counts. INFO/AF is required
for CHARR. The sites must match the sketch's ordered autosomal/X/Y sites; 0.3.5
rejects different bucket counts, but equal counts alone do not prove identity.
Existing sketches need not be regenerated solely for this reporting fix;
rerun relate with their matching sites. Do not mix RNA and genomic panels.

TAFFISH 0.11 command mode needs literal inner quotes for a value containing
spaces, e.g. `--out-dir '"output with spaces"'` or
`--output-prefix '"report with spaces"'`. Plain shell quotes alone are lost at
the automatic command layer. Resource bind physical paths still require safe
no-space names; that restriction does not apply to these quoted analysis paths.

### TAFFISH help

```sh
taf-somalier-v0.3.7-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/somalier/0.3.7-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Requirement |
| --- | --- |
| BAM/CRAM | Coordinate-sorted, indexed; matching local FASTA and .fai |
| VCF/BCF/GVCF | Indexed compressed calls; AD preferred, GT-only uses pseudo-depths |
| sites VCF | Same assembly, chromosome naming and ordered sites as the reference/input |
| .somalier | Consistent ordered sites across compared samples |
| PED/FAM | Expected pedigree; optional for relate, required for pedrel |
| labels TSV | Reference sample IDs and ancestry labels |

Prefer BAM/CRAM or joint calls over single-sample VCF/GVCF when available.
Prepare FASTA/indexes before read-only analysis; no reference download fallback
is required when all local inputs are supplied. Custom references and population
VCFs for find-sites are project inputs, not an app-managed global database.

### Output Notes

extract writes SAMPLE.somalier. relate writes PREFIX.samples.tsv,
PREFIX.pairs.tsv, PREFIX.groups.tsv and PREFIX.html. contamination writes sample
and pair TSVs. ancestry writes PREFIX.somalier-ancestry.tsv and .html. AB_plot
writes its requested HTML. Existing names can be overwritten: use a new output
directory/prefix for each run. Keep input paths/indexes and parent output
directories visible inside the selected backend.

For ancestry, OPENBLAS_NUM_THREADS controls CPU BLAS parallelism. Set it inside
command mode, for example:
```sh
taf-somalier env OPENBLAS_NUM_THREADS=1 somalier ancestry --help
```
Other upstream environment controls (SOMALIER_SAMPLE_NAME,
SOMALIER_ALLOWED_FILTERS, SOMALIER_REPORT_ALL_PAIRS, SOMALIER_AB_HOM_CUTOFF,
SOMALIER_TARGET_AF, SOMALIER_SEED) likewise belong inside the container command/environment.

## Technical Details

Release: [v0.3.7-r1](https://github.com/taffish/somalier/tree/v0.3.7-r1) · [Package manifest](https://github.com/taffish/somalier/blob/68deefafaab9f499803bb4afe63a6b78f9d0eeaa/taffish.toml) · Image: `ghcr.io/taffish/somalier:0.3.7-r1`

<details>
<summary>Package overview</summary>

`somalier` packages [Somalier](https://github.com/brentp/somalier) for TAFFISH.

Package identity:

- name: `somalier`
- command: `taf-somalier`
- kind: `tool`
- version: `0.3.7-r1`
- license: Apache-2.0 (packaging); MIT (upstream)

</details>

<details>
<summary>What This App Packages</summary>

Somalier extracts compact genome sketches for sample identity, relatedness,
pedigree, ancestry and contamination QC. The CLI remains upstream Somalier.
The thin TAFFISH entry adds resource binds and ordinary-user output ownership,
not a second command dispatcher.

The fixed v0.3.7 source is built with Nim 2.2.4 and a complete dependency lock.
This release fixes `find-sites` for population VCFs with nonstandard INFO
field names. For example, `--AN-field COHORT_AN --AF-field COHORT_AF` writes
those values into standard INFO/AN and INFO/AF; other per-record INFO fields
are discarded. Existing sketches do not need conversion. hileup 0.1.0 retains the CIGAR-boundary fix. The narrow
build-only patch still removes the unused legacy brentp/zip declaration that
collides with Arraymancer's zip dependency. Separately, HTML templates embed
checksum-pinned browser assets and license notices; calculations and upstream
interaction code are unchanged. These adaptations are recorded in the image.
A separate narrow presentation patch escapes HTML delimiter characters in
JSON written into original reports. Labels such as `</script>` remain data;
JSON round-tripping preserves their text. This fixes a reproduced upstream
script-boundary injection without changing scientific calculations or output TSVs.
The asset embedder preserves source-map-looking text inside JavaScript strings;
only standalone source-map directives are stripped. This fixes the inherited
AB_plot blank-page failure without replacing the upstream report implementation.

</details>

<details>
<summary>Scope</summary>

All seven public commands are retained: extract, relate, ancestry, AB_plot,
contamination, find-sites and pedrel. Source/entry-point/documentation inspection
found static HTML result viewing, not a desktop/server GUI or optional GUI
distribution. No noVNC, service, GPU, device, port or daemon is introduced.
OpenBLAS provides CPU ancestry PCA/training; NimCUDA/OpenCL in the dependency
graph do not imply a supported Somalier GPU interface.

Production sites, genome FASTA, 1KG sketches and user data are not in the image.
The 1KG label map and tiny test fixtures are bundled; neither is a pretrained
ancestry model. Ancestry remains upstream's experimental feature and trains
from the labeled sketches supplied for that run.

</details>

<details>
<summary>Container Contents</summary>

- somalier and somalier-resources (explicit resource setup/verification)
- HTSlib, OpenBLAS, Python standard library and curl for resource setup
- /opt/somalier/share/ancestry-labels-1kg.tsv
- /opt/somalier/share/doc/somalier/: provenance, lock, patch and HTML asset pins
- /opt/somalier/share/licenses/: upstream, locked Nim/runtime and browser component licenses
- /usr/share/doc/ and /usr/share/common-licenses/: Debian runtime copyright/license notices
- /opt/somalier/share/testdata/: synthetic/upstream tiny fixtures, not references

The compiler, Nimble download cache and development headers stay in the builder.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install TAFFISH and configure Docker, Podman, or Apptainer (native Linux).
The wrapper examples below were validated with TAFFISH 0.11.0.
Refresh the Hub Index and install the exact package version:

```sh
taf update
taf install somalier 0.3.7-r1
taf-somalier-v0.3.7-r1 --version
taf-somalier-v0.3.7-r1 --help
```

The versioned wrapper pins this release; `taf-somalier` is the convenient
unversioned command used below. Installing the app does not install production
sites, genome FASTA or 1KG sketches; prepare those separately as described in
Resources, Databases, and Platform.

</details>

<details>
<summary>HTML and Network Boundary</summary>

relate, ancestry and AB_plot emit single-file interactive HTML with inline,
versioned Plotly, jQuery, Bootstrap and Selectize where needed. Old
plotly-latest references are fixed to their 1.58.5 release; AB_plot retains
2.35.2. Browser component notices are embedded and retained in the image.
No report HTTP service, noVNC port or display is needed: open the generated file
in your host browser. Citation links require networking only if deliberately
clicked. Reports contain sample identifiers and scientific metadata; share only
with authorized readers. TSVs remain independent of the browser.

</details>

<details>
<summary>Testing</summary>

The build installs the official source and checks provenance, files and notices.
CLI, permission, resource and HTML behavior are tested on the final native
images, not used as fragile build-time gates. Packaging tests use small
synthetic or upstream example inputs; they do not validate biological accuracy.
The 0.3.7-r1 candidate was built natively and tested on 2026-11-05. The
uncompressed image is 197,085,503 bytes (amd64) and 197,850,192 bytes (arm64).
Docker and Podman passed on both; the same amd64 image also passed as a
read-only Apptainer SIF on xjp. Five real-wrapper runs exercised all three
reports and the custom INFO regression; direct opening of the original report
files was also checked. Resource checks covered a real HTTPS resume, offline
installation/reuse of the identical archive, tampered payloads with rewritten
inventories, signal recovery and preservation of existing data. Site discovery
was exercised in an isolated test root, not a production administrator install.
The reference database is not part of either image.

Base images and the source, Nim dependencies and report assets are pinned.
Debian package availability may change; do not substitute unverified inputs.

</details>

## Troubleshooting

### Boundaries and Troubleshooting

- Wrong FASTA/sites assembly: correct reference and indexes; the runtime reports the
  mismatch locus. Do not suppress the check to make an extraction pass.
- Missing 1KG reference: run explicit setup or provide labeled local sketches;
  ancestry never downloads a model automatically.
- Missing shared resource: choose the exact prepared RESOURCE_PATH or inspect
  somalier-resources verify. No silent fallback or resource writes on analysis.
- Failed download/cache verification: preserve the diagnostic, inspect the named
  cache file and source; no automatic checksum bypass.
- Reports overwrite their requested filenames; use fresh prefixes.
- Ancestry needs sufficient diverse labeled samples and consistent site order.
  Tiny packaging tests are not accuracy, clinical or population validation.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

TAFFISH packaging: Apache-2.0. Somalier: MIT; hileup: Apache-2.0 (the pinned
source LICENSE, correcting the earlier MIT description). Locked Nim dependencies,
embedded miniz/stb components and Nim runtime notices are retained with source
identities and checksum inventories under /opt/somalier/share/licenses/.
Debian runtime copyright notices remain under /usr/share/doc/ with shared
license texts under /usr/share/common-licenses/; they are not disposable caches.
The fixed browser
libraries retain their own licenses (MIT; Selectize Apache-2.0, with bundled
component notices). Resource permissions are separate, as described above.
Cite [Pedersen et al., Genome Medicine 2020;12:62](https://doi.org/10.1186/s13073-020-00761-2)
for Somalier and [Zenodo 3479773](https://doi.org/10.5281/zenodo.3479773) when
using the 1KG sketches.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
