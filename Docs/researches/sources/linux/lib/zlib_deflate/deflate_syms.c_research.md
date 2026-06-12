# Research: sources/linux/lib/zlib_deflate/deflate_syms.c

## Purpose
`deflate_syms.c` publishes the kernel module symbols for the zlib deflate implementation and supplies module metadata.

## Important APIs/Data Structures
- Exports `zlib_deflate_workspacesize`, `zlib_deflate_dfltcc_enabled`, `zlib_deflate`, `zlib_deflateInit2`, `zlib_deflateEnd`, and `zlib_deflateReset`.
- Uses `EXPORT_SYMBOL()` from the module framework; it does not define data structures of its own.

## Control Flow
There is no runtime control flow beyond static module symbol registration. When the object is linked, the listed deflate functions become available to other kernel code or modules according to normal export rules.

## Dependencies
The file includes `<linux/module.h>`, `<linux/init.h>`, and `<linux/zlib.h>` for symbol export macros, module metadata, and function declarations.

## Integration Points
It ties `deflate.c` into the broader kernel by making the compression API callable outside `lib/zlib_deflate`. The module description and GPL license metadata are consumed by kernel module tooling.

## Risks
The main risk is export drift: if public deflate functions change, are removed, or gain different prototypes, this file must remain aligned with `<linux/zlib.h>` and the implementation. Exporting too broad an API can also preserve ABI expectations inside the kernel.

## Test/Build Signals
Compile/link failures reveal missing implementation symbols or header mismatches. Runtime consumers of zlib deflate are the practical integration test that these exports are visible.
