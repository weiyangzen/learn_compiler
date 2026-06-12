# Research: sources/linux/scripts/patch-kernel

## Purpose
`patch-kernel` applies sequential Linux kernel patch files from a patch directory to a source tree up to an optional target version and optional `-ac` patch level.

## Important APIs/Data Structures
Usage is `patch-kernel [sourcedir [patchdir [stopversion] [-acxx]]]`. Functions include `findFile()` for compressed patch discovery, `applyPatch()`, and `reversePatch()`. Version variables come from the top-level Makefile.

## Control Flow
The script validates paths, parses current kernel version, optionally reverses an existing extraversion patch, increments sublevel patches until the stop version or no further patch, applies an explicit extraversion patch, then optionally applies latest or exact `-ac` patch.

## Dependencies
It depends on POSIX shell, `patch`, `find`, `mktemp`, grep/sed/cut/tr, and decompressors for gzip, bzip, bzip2, xz, zip, compress, or plaintext patches.

## Integration Points
It operates directly on a kernel source tree and top-level Makefile version fields.

## Risks
Reverse patching is generally unsupported except for extraversion handling. It removes `.orig` files and aborts on `.rej`, leaving manual cleanup after failures.

## Test/Build Signals
Signals include `Applying ... done.`, absence of reject files, and final source tree version matching requested patches.
