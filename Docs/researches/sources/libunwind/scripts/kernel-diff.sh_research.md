# Research: sources/libunwind/scripts/kernel-diff.sh

## Purpose
Automates diffing vendored libunwind kernel-related files against a kernel source tree by reading file pairs from `kernel-files.txt`.

## Important APIs/Data Structures
- Shell variables:
  - `kdir=${1:-../kernel}` chooses the kernel tree, defaulting relative to the script.
  - `scriptdir=$(dirname $0)` and `udir=$(dirname $scriptdir)` compute paths, though `udir` is unused.
- Reads `$scriptdir/kernel-files.txt`.
- Uses `eval echo` on each left/right path expression and runs `diff -up $left $right`.

## Control Flow
- The script streams `kernel-files.txt` into a `while read l r` loop.
- For each line, it expands both path expressions with `eval echo`.
- It then runs `diff -up` on each resolved pair.

## Dependencies
- Requires a POSIX shell environment with `dirname`, `cat`, `diff`, and a readable `kernel-files.txt`.
- Implicitly depends on path expressions in `kernel-files.txt` referencing `kdir` or other shell-expandable variables correctly.

## Integration Points
- Supports maintenance workflows for keeping vendored kernel-derived files in sync with an external kernel tree.
- The referenced `kernel-files.txt` is the data source controlling which files are compared.

## Risks
- `eval echo` means entries in `kernel-files.txt` are executed as shell expansions, which is fragile and potentially unsafe if the file content is not trusted.
- `udir` is computed but unused, suggesting minor script drift.
- Unquoted variable expansions can mis-handle spaces in paths.

## Test/Build Signals
- Build signal is irrelevant because this is a shell script.
- Operational signal: running the script against a kernel tree emits unified diffs for expected file pairs and exits cleanly when files match.
