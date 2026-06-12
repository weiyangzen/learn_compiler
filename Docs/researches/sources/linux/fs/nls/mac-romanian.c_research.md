# Research: sources/linux/fs/nls/mac-romanian.c

## Purpose

`mac-romanian.c` provides the Linux NLS conversion table for the Macintosh Romanian code page. It allows filesystem names stored in `macromanian` encoding to be converted to and from Unicode and registers the conversion as a kernel NLS module.

## Important APIs/Data Structures

The file defines `charset2uni[256]` for byte-to-Unicode conversion. Reverse lookup is organized by `page_uni2charset[256]` over `page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, and `pagef8`. `charset2lower[256]` and `charset2upper[256]` contain code-page-specific case folding, including Romanian accented letters. A static `struct nls_table table` binds those arrays and the functions under `.charset = "macromanian"`.

## Control Flow

Initialization calls `register_nls(&table)` from `init_nls_macromanian()`. Cleanup calls `unregister_nls(&table)` from `exit_nls_macromanian()`. The `uni2char()` callback checks output capacity, selects a reverse page from the Unicode high byte, emits one mapped byte, and reports standard negative errno values for no space or no mapping. The `char2uni()` callback reads one input byte, writes the mapped Unicode code point, and rejects table entry `0x0000`.

## Dependencies

The module uses standard Linux module and NLS headers and errno definitions. It depends on the shared NLS registry implementation for registration and module lifetime behavior. Its conversion behavior is entirely table-driven from generated Unicode/charset mapping data.

## Integration Points

The registered charset name `macromanian` is the filesystem-facing lookup key. Once loaded, the NLS core exposes this table to code that needs filename conversion, comparison, or case normalization for Macintosh Romanian volumes or encoded names. Module metadata declares `NLS Codepage macromanian` and the dual BSD/GPL license.

## Risks

Romanian diacritic handling is the primary correctness risk: if forward, reverse, lower, or upper tables disagree, filenames can fail to round trip or compare incorrectly. The sparse reverse table means unsupported Unicode characters fail with `-EINVAL`, so callers must handle conversion loss. Generated static data is large enough that manual edits are risky and should be treated as table regeneration work.

## Test/Build Signals

Build checks should compile the module cleanly and resolve NLS registration. Runtime signals include successful `macromanian` lookup, one-byte conversion returns for mapped Romanian letters, stable ASCII behavior, expected unmapped-character failures, and correct lower/upper folding for Romanian-specific alphabetic bytes. Round-trip tests should sample every non-null reverse page.
