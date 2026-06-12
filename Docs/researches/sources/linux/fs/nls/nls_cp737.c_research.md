# Research: sources/linux/fs/nls/nls_cp737.c

## Purpose
This file implements the Linux NLS table module for code page 737, a Greek DOS charset. It translates between raw CP737 filename bytes and Unicode, supplies the reverse Unicode-to-byte mapping for exact representable characters, and provides byte-oriented uppercase/lowercase maps for CP737 names.

## Important APIs/Data Structures
- `charset2uni[256]` is the forward byte-to-Unicode map, with direct ASCII coverage and Greek letters, symbols, and box-drawing characters in the high-byte range.
- Reverse lookup pages `page00`, `page03`, `page20`, `page22`, and `page25` cover Latin-1/control/ASCII, Greek, general punctuation or symbols used by this charset, mathematical symbols, and box-drawing/block elements.
- `page_uni2charset[256]` connects Unicode high bytes to those reverse tables and leaves unsupported pages as `NULL`.
- `charset2lower[256]` and `charset2upper[256]` provide CP737 byte case conversion, especially for Greek upper/lower byte pairs.
- `uni2char()`, `char2uni()`, `table`, `init_nls_cp737()`, and `exit_nls_cp737()` are the conversion and lifecycle entry points.

## Control Flow
Module load registers the table named `"cp737"` through `register_nls()`. `uni2char()` handles one Unicode code point at a time: it validates output capacity, derives the Unicode high page and low offset, locates the reverse page, and writes a single byte when the mapping slot is nonzero. Missing pages or zero slots return `-EINVAL`.

`char2uni()` handles one input byte by indexing `charset2uni`. If the resulting Unicode value is zero, it returns `-EINVAL`; otherwise it reports that one byte was consumed. The module exit path unregisters the same table through `unregister_nls()`.

## Dependencies
The file uses `<linux/module.h>` for module declarations, `<linux/nls.h>` for `struct nls_table`, `register_nls()`, and `unregister_nls()`, and `<linux/errno.h>` for `-ENAMETOOLONG` and `-EINVAL`. The tables are generated from Unicode charset data and rely on `wchar_t` for Unicode code points.

## Integration Points
The primary integration point is the kernel NLS registry under charset name `cp737`. Filesystems that mount media encoded in Greek CP737 can request this table for filename import/export and use the case maps for lookup normalization. The module metadata identifies it as `NLS Codepage 737 (Greek)`.

## Risks
Only exact Unicode-to-CP737 mappings are supported, so visually similar Greek or symbol code points can fail conversion. The zero sentinel means byte zero and unmapped reverse entries are not distinguishable in the callbacks. Case folding is table-specific; an incorrect high-byte entry can produce filename lookup mismatches. `char2uni()` does not check `boundlen`, so callers must enforce input availability.

## Test/Build Signals
Compile-time signals include the static page tables, the `cp737` table initializer, and module init/exit macros. Runtime tests should verify Greek capital/lowercase round trips, representative box-drawing characters, ASCII passthrough, `-EINVAL` for unsupported Unicode pages, `-ENAMETOOLONG` for zero output length, and registration/unregistration of the `cp737` NLS table.
