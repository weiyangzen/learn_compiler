# Research: sources/linux/scripts/package/gen-diff-patch

## Purpose
`gen-diff-patch` writes local Git differences to a patch file and warns if untracked files may be omitted from a source package.

## Important APIs/Data Structures
The API is `gen-diff-patch <patch-path>`. It uses `${srctree:-.}` as the Git repository root.

## Control Flow
The script creates the output directory, writes `git diff HEAD`, exits if the patch is empty or no untracked files exist, and otherwise prints a prominent warning about untracked files.

## Dependencies
It depends on POSIX shell and Git.

## Integration Points
`mkdebian --need-source` uses it to include local modifications as a quilt patch in Debian source package metadata.

## Risks
It intentionally does not include untracked files, so source packages can be incomplete if new files were not added to Git.

## Test/Build Signals
Expected output is a patch file at the requested path; warnings indicate local diff plus untracked files.
