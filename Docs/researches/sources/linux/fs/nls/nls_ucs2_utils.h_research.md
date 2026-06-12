# Research: sources/linux/fs/nls/nls_ucs2_utils.h

## Purpose
This header provides inline UCS-2 string utilities and uppercase conversion helpers for kernel users such as filesystem code handling UTF-16/UCS-2 names.

## Important APIs/Data Structures
It defines Windows-reserved filename private-use constants such as `UNI_ASTERISK`, `UNI_QUESTION`, and `UNI_SLASH`. Inline APIs include `UniStrcat`, `UniStrchr`, `UniStrcmp`, `UniStrcpy`, `UniStrlen`, `UniStrnlen`, `UniStrncat`, `UniStrncmp`, `UniStrncmp_le`, `UniStrncpy`, `UniStrncpy_le`, `UniStrstr`, `UniToupper`, and `UniStrupr`. It consumes `struct UniCaseRange`, `NlsUniUpperTable`, and `NlsUniUpperRange`.

## Control Flow
Most helpers are simple null-terminated UCS-2 string loops. The `_le` variants convert little-endian 16-bit values while comparing or copying. `UniToupper` first uses `NlsUniUpperTable` for low values, then scans `NlsUniUpperRange` in ascending order and applies a signed delta. `UniStrupr` walks a little-endian string and uppercases each character in place.

## Dependencies
The header depends on byte-order helpers, `linux/types.h`, `linux/nls.h`, `linux/unicode.h`, and `nls_ucs2_data.h`. If `UNIUPR_NOUPPER` is defined, uppercase helpers are excluded.

## Integration Points
Filesystem Unicode code can include this header to avoid duplicating UCS-2 string logic. It integrates with `nls_ucs2_utils.c`, which provides the exported uppercase tables.

## Risks
Most functions assume valid null-terminated UCS-2 buffers and do not know destination capacity beyond explicit `n` arguments. The little-endian copy helper name says "to little-endian" but uses `__le16_to_cpu` on source elements, so call sites must be checked for actual type expectations. Case conversion is not full Unicode case folding.

## Test/Build Signals
Build signals include successful inline use with the exported tables. Tests should cover string copy/concat length boundaries, endian-aware compare/copy, substring search, uppercase conversion for base and range-table characters, and unchanged output for unmapped characters.
