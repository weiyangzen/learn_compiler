# Research: sources/linux/fs/nls/mac-turkish.c

## Purpose

`mac-turkish.c` implements the Linux NLS table for the Macintosh Turkish code page. It translates filesystem names between `macturkish` single-byte encoding and Unicode, including Turkish-specific Latin characters and case behavior.

## Important APIs/Data Structures

Forward conversion uses `charset2uni[256]`. Reverse conversion uses `page_uni2charset[256]` over `page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, and `pagef8`. The case conversion arrays `charset2lower[256]` and `charset2upper[256]` are especially important for Turkish because dotted and dotless I behavior can differ from simple ASCII assumptions. The static `struct nls_table table` publishes the charset name `macturkish` with `uni2char()` and `char2uni()` callbacks.

## Control Flow

`init_nls_macturkish()` registers the table during module initialization, and `exit_nls_macturkish()` unregisters it during module exit. Conversion from Unicode checks output buffer size, selects a reverse mapping page, writes one byte for mapped values, or returns `-EINVAL`. Conversion from byte input indexes `charset2uni` and returns one consumed byte unless the mapping is zero.

## Dependencies

The file includes Linux module, kernel, string, NLS, and errno headers. It depends on `register_nls()` and `unregister_nls()` from the NLS base layer. The static mapping arrays are generated from Unicode and charset tables and are not recalculated at runtime.

## Integration Points

Filesystem charset loading integrates through the registered `macturkish` NLS table. The lower and upper arrays are used by filesystem code that performs byte-level case folding through NLS. Module metadata identifies the module as `NLS Codepage macturkish` and marks it as dual BSD/GPL licensed.

## Risks

Turkish case rules make `charset2lower` and `charset2upper` a higher-risk area than in many Western code pages; incorrect dotted/dotless mappings can affect filename matching. Reverse mappings are sparse and return `-EINVAL` for unsupported Unicode, so full Unicode filenames cannot be assumed convertible. Any mismatch between generated forward and reverse mappings can create irreversible filename conversion.

## Test/Build Signals

Useful build signals are clean compilation and successful NLS module registration. Runtime tests should cover `macturkish` lookup, ASCII identity cases, Turkish letters such as dotted/dotless I and g-breve where mapped by the table, punctuation/symbol pages, no-output-space handling via `-ENAMETOOLONG`, and unmapped Unicode failures through `-EINVAL`.
