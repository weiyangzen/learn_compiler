# Research: sources/linux/fs/nls/mac-greek.c

## Purpose

`mac-greek.c` provides the Linux NLS translation table for the classic Macintosh Greek code page. It lets filesystem code translate between byte-oriented on-disk names encoded as `macgreek` and Unicode `wchar_t` values, and it registers that conversion table as a loadable NLS module.

## Important APIs/Data Structures

The core data structures are `charset2uni[256]`, which maps each input byte to a Unicode code point, `page_uni2charset[256]`, which indexes reverse-mapping pages by the high byte of a Unicode value, and the per-page arrays `page00`, `page01`, `page03`, `page20`, `page21`, and `page22`. `charset2lower[256]` and `charset2upper[256]` provide byte-preserving case conversion tables for filesystem name folding. The exposed behavior is collected in a static `struct nls_table table` with `.charset = "macgreek"`, `.uni2char`, `.char2uni`, `.charset2lower`, and `.charset2upper`.

## Control Flow

At module initialization, `init_nls_macgreek()` calls `register_nls(&table)`. At module exit, `exit_nls_macgreek()` calls `unregister_nls(&table)`. Runtime conversion from Unicode to the code page enters `uni2char()`: it checks `boundlen`, splits the Unicode value into high and low bytes, selects a reverse page from `page_uni2charset`, writes the mapped byte if present, and returns either `1`, `-ENAMETOOLONG`, or `-EINVAL`. Runtime conversion from a code-page byte enters `char2uni()`, indexes `charset2uni`, rejects a resulting `0x0000`, and otherwise returns one consumed byte.

## Dependencies

The file depends on Linux module and NLS interfaces from `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`. It relies on `register_nls()` and `unregister_nls()` from the shared NLS base implementation, plus errno values such as `-EINVAL` and `-ENAMETOOLONG`. The translation tables are generated from Unicode and charset data rather than computed dynamically.

## Integration Points

The integration contract is the `struct nls_table` consumed by `nls_base.c` lookup and module-loading paths. Filesystems that request the `macgreek` charset receive this table through `load_nls()` or equivalent mount option handling. The module metadata advertises `MODULE_DESCRIPTION("NLS Codepage macgreek")` and a dual BSD/GPL license for normal kernel module discovery.

## Risks

The table treats a Unicode mapping result of `0x0000` as invalid, so NUL cannot be represented as ordinary filename content. Reverse mappings use `0` as the sentinel for unmapped characters, which means table generation must avoid ambiguity. Any typo in the generated page arrays can silently corrupt filename round trips. Case-folding correctness depends entirely on the static `charset2lower` and `charset2upper` tables matching the Macintosh Greek semantics expected by mounted filesystems.

## Test/Build Signals

Build signals are successful compilation of the NLS module and resolution of the NLS registration symbols. Runtime signals include successful `register_nls()` during module initialization, successful lookup by charset name `macgreek`, expected one-byte return values for mapped characters, and `-EINVAL` for unmapped Unicode values. Round-trip tests should cover ASCII bytes, Greek letters from Unicode page `0x03`, punctuation/symbol pages, and case-table behavior.
