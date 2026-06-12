# Research: sources/linux/fs/nls/mac-inuit.c

## Purpose

`mac-inuit.c` supplies the Linux NLS table for the Macintosh Inuit code page. It supports filesystem filename conversion between single-byte `macinuit` encoded data and Unicode, including mappings for Canadian Aboriginal syllabics used by the code page.

## Important APIs/Data Structures

The byte-to-Unicode path uses `charset2uni[256]`. The Unicode-to-byte path uses `page_uni2charset[256]` to select sparse reverse pages: `page00`, `page01`, `page14`, `page15`, `page16`, `page20`, and `page21`. The presence of pages `0x14`, `0x15`, and `0x16` is the file-specific signal that this table covers Canadian syllabics in addition to Latin and punctuation ranges. `charset2lower[256]` and `charset2upper[256]` are provided to the static `struct nls_table table` with `.charset = "macinuit"`.

## Control Flow

The module lifecycle is direct: `module_init(init_nls_macinuit)` registers the table, and `module_exit(exit_nls_macinuit)` unregisters it. `uni2char()` validates that at least one output byte is available, splits the Unicode value into page and offset, looks up a reverse mapping, and returns one output byte or an errno. `char2uni()` maps the current input byte through `charset2uni` and rejects the zero mapping.

## Dependencies

This file depends on Linux's module and NLS APIs plus errno definitions. It has no runtime parser or external mapping dependency; all mapping data is static and generated. The shared NLS base provides registration, lookup, module ownership, and filesystem-facing table dispatch.

## Integration Points

The primary integration point is the NLS table registered under `macinuit`. Filesystem code that loads this charset receives the function pointers and case tables through the NLS registry. The module description, `NLS Codepage macinuit`, and dual BSD/GPL license connect it to standard kernel module metadata paths.

## Risks

The table is sparse over high Unicode pages, so unsupported syllabic or punctuation characters correctly return `-EINVAL`; callers must handle that instead of assuming Unicode coverage is broad. Case mapping for syllabics is mostly identity-like compared with Latin code pages, so consumers relying on case folding need to understand the table's exact byte-level behavior. Generated forward and reverse tables must remain synchronized or non-ASCII filename round trips will be lossy.

## Test/Build Signals

Build success should cover the module initializer, exit function, static table shapes, and NLS symbols. Runtime validation should exercise registration for `macinuit`, ASCII conversions, selected Canadian syllabic characters from pages `0x14` through `0x16`, punctuation from pages `0x20` and `0x21`, and invalid Unicode points that should return `-EINVAL`. Case-table checks should verify that Latin folding still behaves as expected.
