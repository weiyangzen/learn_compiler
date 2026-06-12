# Research: sources/llvm-project/libcxx/include/__cxx03/__support/xlocale/__strtonum_fallback.h

## Purpose
Provides fallback locale-aware string-to-number conversion functions for platforms without native `_l` variants.

## Important APIs/Data Structures
Defines wrappers for functions such as `strtof_l`, `strtod_l`, `strtold_l`, and integer conversion variants by forwarding to the non-locale C library conversions while accepting a locale parameter.

## Control Flow
Each fallback ignores or minimally handles the locale argument, then invokes the corresponding global-locale `strto*` function from `stdlib.h` and returns its result and end pointer behavior.

## Dependencies
Includes `__config` and libc++ wrapped `stdlib.h`.

## Integration Points
Used by locale, numeric parsing, and string conversion internals that are written against `_l` APIs but must build on platforms without them.

## Risks
Locale arguments are not truly honored, so decimal separators and digit classification follow the active global C locale. This is a correctness risk if selected where per-locale numeric conversion is required.

## Test/Build Signals
Build tests should instantiate all expected wrappers. Runtime tests should cover C-locale conversions, end-pointer handling, error/errno propagation, and configuration tests ensuring native `_l` functions are preferred when available.
