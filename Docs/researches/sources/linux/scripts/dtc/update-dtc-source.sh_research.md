# Research: sources/linux/scripts/dtc/update-dtc-source.sh

## Purpose
`update-dtc-source.sh` imports a newer upstream dtc snapshot into the Linux `scripts/dtc` copy. It builds and checks the adjacent upstream dtc tree, copies selected dtc/libfdt sources into the kernel tree, adjusts local include style, stages the copied files, and creates a signed git commit.

## Important APIs/data structures
- `DTC_UPSTREAM_PATH` and `DTC_LINUX_PATH` define the assumed sibling-tree layout.
- `DTC_SOURCE`, `LIBFDT_SOURCE`, and `FDTOVERLAY_SOURCE` are the authoritative file lists copied by the script.
- `get_last_dtc_version()` extracts the previous upstream tag/hash from `git log scripts/dtc/`.

## Control flow
The script runs with `set -ev`. It computes the last imported dtc version, changes to the upstream dtc tree, runs `make clean` and `make check`, captures `git describe HEAD` and the upstream log, then copies source files into Linux. It patches two libfdt includes from angle brackets to quotes, stages everything, builds a commit message listing upstream commits, and invokes `git commit -e -v -s`.

## Dependencies
It depends on POSIX shell commands plus `git`, `make`, `cp`, and `sed`. It also assumes the upstream dtc repository sits at `../dtc` relative to the Linux source root.

## Integration points
This is a maintainer utility rather than a normal build input. Its output updates files consumed by the dtc host build and the in-tree libfdt users.

## Risks
The script makes strong layout and git-history assumptions, and the comments note that `make check` may not fail the script when a testcase fails. It also creates a commit directly, so a dirty tree or unexpected staged files can contaminate the result.

## Test/build signals
Primary signals are successful upstream `make clean` and `make check`, a sane `dtc_version`, staged changes limited to the listed files, and a reviewable generated commit message.
