# Research: sources/linux/fs/nls/nls_cp437.c

## Purpose
This file implements the Linux NLS table module for IBM code page 437, described in the module metadata as the United States/Canada DOS charset. It provides exact single-byte CP437 to Unicode conversion, Unicode back to CP437 conversion, and codepage-specific uppercase/lowercase byte folding for filesystems that store names in this legacy encoding.

## Important APIs/Data Structures
- `charset2uni[256]` maps every input byte to a `wchar_t` Unicode code point, with ASCII bytes mapped directly and high bytes covering Latin, Greek, math, block, and box-drawing characters.
- Reverse lookup pages `page00`, `page01`, `page03`, `page20`, `page22`, `page23`, and `page25` map selected Unicode high-byte pages back to CP437 bytes.
- `page_uni2charset[256]` indexes those page tables by the high byte of the Unicode value; unsupported Unicode pages are `NULL`.
- `charset2lower[256]` and `charset2upper[256]` implement CP437-aware byte case folding, including extended Latin and selected Greek mappings where the codepage has exact pairs.
- `uni2char()`, `char2uni()`, and `struct nls_table table` are the NLS callbacks and registration object for charset name `"cp437"`.

## Control Flow
When the module is loaded, `init_nls_cp437()` registers `table` with `register_nls()`. Filesystem NLS users then call `char2uni()` to translate one raw CP437 byte through `charset2uni`, or `uni2char()` to translate one Unicode code point through the high-byte indexed reverse tables.

`uni2char()` first rejects an output buffer length of zero or less with `-ENAMETOOLONG`. It splits the Unicode value into high and low bytes, selects a reverse page from `page_uni2charset`, and succeeds only if that page exists and the low-byte slot is nonzero. `char2uni()` reads one byte, assigns the forward table result, and returns `-EINVAL` when that result is `0x0000`. Module unload calls `exit_nls_cp437()`, which unregisters the same table.

## Dependencies
The file depends on Linux module support, the kernel NLS API from `<linux/nls.h>`, and errno values from `<linux/errno.h>`. The generated table comment states that the mappings come from Unicode Organization charset data and that Unicode-to-charset conversion keeps only exact mappings.

## Integration Points
The integration point is the registered `nls_table` named `cp437`. FAT, VFAT, NTFS, isofs, or other filesystem paths that request this charset can use the callbacks for filename conversion and the byte case tables for case-insensitive comparison. The module metadata exposes the implementation as a loadable kernel module with a dual BSD/GPL license.

## Risks
The reverse tables use zero as the "no mapping" sentinel, so Unicode NUL cannot be emitted even though byte `0x00` appears in `charset2uni`. `char2uni()` ignores `boundlen`, assuming the caller has provided at least one byte. Any edits to the generated tables can break round-trip behavior or case folding. CP437 includes many box-drawing and symbol characters, so confusing similar Unicode symbols can silently make valid legacy names unrepresentable.

## Test/Build Signals
Build signals are successful compilation of the static tables, module init/exit functions, and `MODULE_DESCRIPTION("NLS Codepage 437 (United States, Canada)")`. Runtime checks should load the `cp437` NLS table, verify ASCII and high-byte round trips, confirm unmapped Unicode returns `-EINVAL`, check `boundlen <= 0` in `uni2char()`, and validate representative case-folding pairs.
