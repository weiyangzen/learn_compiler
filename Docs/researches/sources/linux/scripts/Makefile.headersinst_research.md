# Research: sources/linux/scripts/Makefile.headersinst

## Purpose
`Makefile.headersinst` installs exported UAPI headers into `usr/include`, preprocessing them to remove kernel-only sections.

## Important APIs/data structures
It computes `src`, `gen`, `dst`, subdirectory and header lists, `duplicated`, `unwanted`, and uses `cmd_install` through `scripts/headers_install.sh`.

## Control flow
The makefile includes optional source `Kbuild`, scans source and generated header subdirectories, filters `no-export-headers`, warns about generated/source duplicates, creates needed destination directories, installs wanted headers, removes stale headers, and includes saved `.cmd` files.

## Dependencies
It depends on header tree layout, generated UAPI headers, `find`, shell utilities, and `scripts/headers_install.sh`.

## Integration points
Top-level `headers_install` targets use it to populate userspace header exports.

## Risks
Header scanning via `find` can be expensive and depends on accurate `no-export-headers`. Duplicate source/generated names intentionally prefer source headers but may indicate build metadata drift.

## Test/build signals
Expected output is updated headers under `usr/include` and removal of obsolete exported headers.
