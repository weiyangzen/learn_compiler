# Research: sources/linux/scripts/remove-stale-files

## Purpose
`remove-stale-files` deletes known generated artifacts that were removed, renamed, or moved in the build system so stale files do not break incremental builds or appear as misleading untracked files.

## Important APIs/Data Structures
There are no custom APIs. The script is a curated list of `rm -f` commands guarded by explanatory comments. Current entries remove an old SELinux `genheaders` binary, top-level `*.spec`, and `lib/test_fortify.log`.

## Control Flow
The script enables `set -e` and then executes each removal command unconditionally. `rm -f` keeps missing files from being fatal.

## Dependencies
It depends only on POSIX shell behavior and `rm`. The paths are relative to the kernel build/source working directory used by Kbuild.

## Integration Points
Kbuild runs this before normal build work so stale generated files are cleared before they can influence targets or developer status output.

## Risks
Entries must remain tightly scoped to stale generated files. Adding broad globs or source paths could delete developer work. Since it is intended as a temporary holding area, stale entries should not accumulate indefinitely.

## Test/Build Signals
A clean invocation should be silent and exit zero. Build fixes are indirect: stale files no longer cause incremental build failures or unexpected untracked artifacts.
