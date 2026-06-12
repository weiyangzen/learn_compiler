# Research: sources/linux/fs/nls/nls_ucs2_data.h

## Purpose
This header declares the shared UCS-2 case-conversion data used by the NLS UCS-2 utility helpers.

## Important APIs/Data Structures
It defines `struct UniCaseRange` with `start`, `end`, and `table` fields. It declares `NlsUniUpperTable[512]` for low Unicode values and `NlsUniUpperRange[]` for compressed higher-range uppercase deltas.

## Control Flow
The header has no runtime control flow. It provides declarations consumed by inline functions in `nls_ucs2_utils.h` and definitions supplied by `nls_ucs2_utils.c`.

## Dependencies
It requires `wchar_t` to be visible from including context. Its include guard `_NLS_UCS2_DATA_H` prevents duplicate declarations.

## Integration Points
`nls_ucs2_utils.h` includes this header to implement `UniToupper` and `UniStrupr`. `nls_ucs2_utils.c` defines and exports the declared tables for GPL users.

## Risks
The `table` pointer is mutable in the type even though the range array is exported as const; accidental writes through the pointer would corrupt global case behavior. Any mismatch between declarations here and definitions in `nls_ucs2_utils.c` would break build or runtime case conversion.

## Test/Build Signals
Build signals include successful inclusion from `nls_ucs2_utils.h` and matching exported symbols from `nls_ucs2_utils.c`. Tests should exercise `UniToupper` across base-table and range-table characters.
