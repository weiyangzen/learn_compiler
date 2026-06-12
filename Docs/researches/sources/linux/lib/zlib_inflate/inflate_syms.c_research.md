# Research: sources/linux/lib/zlib_inflate/inflate_syms.c

## Purpose
`inflate_syms.c` exports the kernel zlib inflate API and provides module metadata.

## Important APIs/Data Structures
- Exports `zlib_inflate_workspacesize`, `zlib_inflate`, `zlib_inflateInit2`, `zlib_inflateEnd`, `zlib_inflateReset`, `zlib_inflateIncomp`, and `zlib_inflate_blob`.
- Uses module macros for description and GPL license.

## Control Flow
The file has no runtime control flow beyond static symbol export registration during linking/module loading.

## Dependencies
It includes `<linux/module.h>`, `<linux/init.h>`, and `<linux/zlib.h>` for export and declaration support.

## Integration Points
Other kernel subsystems and modules use these exports for decompression. `zlib_inflate_blob()` from `infutil.c` is exported alongside the streaming API for one-shot raw DEFLATE blobs.

## Risks
Export declarations must remain synchronized with implemented functions and `<linux/zlib.h>`. Removing or renaming an export can break existing kernel consumers.

## Test/Build Signals
Link-time symbol resolution validates the export list. Downstream module builds and boot/decompression users provide integration coverage.
