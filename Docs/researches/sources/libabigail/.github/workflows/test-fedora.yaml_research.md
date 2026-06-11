# Research: sources/libabigail/.github/workflows/test-fedora.yaml

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/.github/workflows/test-fedora.yaml`
- Purpose: matrix smoke test running `abidw --abidiff` across many Fedora-shipped shared libraries inside a Fedora-based libabigail container.
- Important configuration: large matrix of `[library path, package name]`; each run installs the package via `dnf`, finds matching files, and runs `abidw --abidiff`.
- Dependencies: container `ghcr.io/woodard/libabigail`, Fedora package names, `dnf`, `findutils`, `abidw`.
- Integration role: broad compatibility coverage against real-world library layouts and ABIs, especially for packaged ELF variations.
- Risks: `find -type f $libpath*` relies on shell expansion and may behave unexpectedly for paths with no matches; output only echoes exit codes rather than failing per-file explicitly unless `abidw` exits nonzero in the loop context.
- Study notes: this is more of a corpus-coverage CI job than a strict unit test; the package matrix documents intended ecosystem support.
