# Research: sources/gcc/libgo/merge.sh

## Purpose
This maintenance script semi-automates importing changes from the upstream Go repository into libgo. It clones the old merged revision and a newer revision, then applies either straight copies, removals, or `diff3` merges against the local libgo working tree.

## Important APIs/Data Structures
The key input files are the local `MERGE` marker and the user-supplied upstream Git repository plus optional revision. Internally it uses temporary directories `libgo-merge-old` and `libgo-merge-new`, plus a `merge()` helper that compares `old`, `new`, and local `libgo` paths.

## Control Flow
The script validates that it is run from a libgo source directory, reads the last merged revision from `MERGE`, clones/checks out both old and new upstream trees, and walks file differences through `merge()`. That helper distinguishes new files, removed files, unchanged files, fast-forward updates, and local modifications that require `diff3`, surfacing conflicts but leaving hard cases for the user.

## Dependencies
It depends on Git, `diff3`, `cmp`, `sed`, shell utilities, and network or local repository access. It also assumes the repository layout is compatible with libgo’s expected upstream structure.

## Integration Points
This is a source-maintenance tool rather than a build step. It integrates with the libgo vendor/import workflow and updates the `MERGE` revision marker after a successful human-reviewed sync.

## Risks
It performs destructive workspace operations like removing files and overwriting local copies, so it should not be run in an unprotected tree. It also intentionally punts on semantic conflicts, directory/file transitions, and any mismatch between upstream and libgo layout, making manual review essential.

## Test/Build Signals
The practical signal is generated output or a successful build step that consumes this script without mismatches.
