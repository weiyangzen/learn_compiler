# Research: sources/gcc/libstdc++-v3/config/locale/generic/collate_members.cc

## Purpose
Implements generic `collate` facet operations using the process-global C locale collation functions.

## Important APIs/Data Structures
Defines `_M_compare` and `_M_transform` for both `char` and `wchar_t`, using `strcoll`, `strxfrm`, and their wide-character counterparts where available.

## Control Flow
The compare members delegate directly to libc collation and normalize the sign of the result. Transform members request a transformed sort key from libc for later lexicographic comparison.

## Dependencies
Depends on `<locale>`, `<cstring>`, and the platform's global-locale collation routines.

## Integration Points
Used by the generic locale backend, which effectively means classic/global locale semantics rather than stored locale objects.

## Risks
Because this backend does not manage per-thread locale objects, behavior follows the currently installed process locale. That limits thread safety and reproducibility when multiple locale expectations coexist.

## Test/Build Signals
Build signal: generic locale collation path. Test signal: basic collation tests under the classic locale are the expected coverage.
