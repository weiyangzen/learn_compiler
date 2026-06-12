# Research: sources/linux/fs/nls/nls_cp1251.c

## Purpose

`nls_cp1251.c` provides the Linux NLS table for Windows code page 1251, a Cyrillic code page noted in the module description for Bulgarian and Belarusian. It maps CP1251 filesystem bytes to Unicode and back.

## Important APIs/Data Structures

`charset2uni[256]` maps CP1251 input bytes to Unicode. Reverse mappings are held in `page00`, `page04`, `page20`, and `page21`, selected by `page_uni2charset[256]`; `page04` is the main Cyrillic Unicode page. `charset2lower[256]` and `charset2upper[256]` encode CP1251-aware case folding. A static `struct nls_table table` registers `.charset = "cp1251"`.

## Control Flow

At load time, `init_nls_cp1251()` calls `register_nls(&table)`. At unload time, `exit_nls_cp1251()` calls `unregister_nls(&table)`. `uni2char()` checks `boundlen`, splits the Unicode value into high and low bytes, finds a reverse page, and emits one byte when a mapping exists. `char2uni()` maps one input byte through `charset2uni` and rejects zero results.

## Dependencies

The module depends on Linux module, kernel, string, NLS, and errno headers. It relies on `nls_base.c` for table registration and lookup. The mapping arrays are generated and include Cyrillic, punctuation, and symbol coverage specific to CP1251.

## Integration Points

The registered charset name `cp1251` is used by filesystem NLS loading. Once loaded, filesystems call the table callbacks for filename conversion and use the case arrays for byte-level case folding. Module metadata marks the table as `NLS Windows CP1251 (Bulgarian, Belarusian)` with a dual BSD/GPL license.

## Risks

Cyrillic case folding and special letters must match CP1251 semantics; mistakes can directly affect filename lookup on case-insensitive paths. Unsupported Unicode characters fail conversion with `-EINVAL`, so users cannot assume broad Unicode support. Forward and reverse table mismatch is the main generated-data risk.

## Test/Build Signals

Useful build signals are clean compilation and successful NLS registration. Runtime tests should confirm lookup by `cp1251`, ASCII identity behavior, Cyrillic round trips from Unicode page `0x04`, punctuation from pages `0x20` and `0x21`, invalid Unicode failures, and lower/upper folding for Cyrillic uppercase and lowercase byte ranges.
