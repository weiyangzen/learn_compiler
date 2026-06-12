# Research: sources/gcc/libstdc++-v3/config/locale/darwin/ctype_members.cc

## Purpose
Implements Darwin-specific `ctype<wchar_t>` members, especially widening/narrowing tables and locale-switching behavior for wide-character classification and conversion.

## Important APIs/Data Structures
Defines locale-sensitive `ctype<char>::_M_initialize_ctype()` behavior through `_S_create_c_locale` calls, `ctype<wchar_t>::_M_convert_to_wmask`, widening/narrowing members, and `_M_initialize_ctype` that fills `_M_widen`, `_M_narrow`, and `_M_narrow_ok`.

## Control Flow
When a named locale different from the classic locale is requested, the facet destroys and recreates its C locale handle. Wide conversion functions use precomputed `_M_widen`/`_M_narrow` tables when possible, falling back to libc conversion for characters outside the cheap table path. `_M_initialize_ctype` tests whether ASCII round-trips cleanly, sets `_M_narrow_ok`, and seeds the widening table with `btowc`.

## Dependencies
Depends on `<locale>`, Darwin's internal `<bits/c++locale_internal.h>`, and libc character conversion routines such as `btowc`.

## Integration Points
Backs the `std::ctype<wchar_t>` facet on Darwin, so formatted/extracted stream operations and locale-aware classification rely on these cached conversions.

## Risks
Table initialization must match Darwin libc behavior for the active locale. Incorrect `_M_narrow_ok` detection or stale locale handles would cause wrong character classification or lossy narrow/widen behavior.

## Test/Build Signals
Build signal: selected only on Darwin locale builds. Test signal: locale facet tests that exercise widen/narrow, `toupper`/`tolower`, and non-classic locale installation on Darwin are the useful checks.
