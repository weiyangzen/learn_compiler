# Research: sources/linux/tools/power/cpupower/utils/version-gen.sh

## Purpose
This shell script generates the cpupower utility version string during build. It prefers a Git-derived version and falls back to the kernel top-level Makefile version fields.

## Important APIs/Data Structures
The script uses shell variables `VN` and `LF`. It calls `git describe --abbrev=4 HEAD`, `git update-index --refresh`, `git diff-index --name-only HEAD --`, `sed`, `grep`, `tr`, and `expr`. It reads `../../../Makefile` when Git metadata is unavailable.

## Control Flow
If a `.git` directory/file exists three levels up and `git describe` returns a single-line tag matching `v[0-9]*`, the script refreshes the index, appends `-dirty` when there are worktree differences, and converts hyphens to dots. Otherwise it evaluates `VERSION`, `PATCHLEVEL`, `SUBLEVEL`, and `EXTRAVERSION` from the kernel Makefile and concatenates them. Finally it strips an optional leading `v` and echoes the result.

## Dependencies
It must be run from `tools/power/cpupower/` as documented. It depends on POSIX shell tools, git when available, and the relative kernel Makefile layout.

## Integration Points
The cpupower build uses this script to populate package/version macros included in `cpupower.c` output.

## Risks
Using `eval` on Makefile-derived lines assumes trusted source content. The relative path requirement makes the script fragile if invoked from the wrong directory. Dirty detection can mark unrelated kernel tree changes in the version string.

## Test/Build Signals
Test in a Git tree, a dirty Git tree, and an exported source tree without Git metadata. Verify `cpupower --version` reflects the generated value.
