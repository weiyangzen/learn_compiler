# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/collate_members.cc

## Purpose
Implements DragonFly locale-aware string collation for both `char` and `wchar_t` facets.

## Important APIs/Data Structures
Defines `collate<char>::_M_compare`, `collate<char>::_M_transform`, and the corresponding `wchar_t` members using `strcoll_l`, `strxfrm_l`, `wcscoll_l`, and `wcsxfrm_l`.

## Control Flow
The compare members delegate directly to the locale-specific libc compare routine and normalize its tri-state integer result to the `collate` contract. Transform members call the corresponding `xfrm` function to compute sort keys in the active facet locale.

## Dependencies
Depends on `<locale>`, `<cstring>`, and DragonFly locale-specific collation APIs.

## Integration Points
Used by `std::collate` on DragonFly, feeding locale-aware ordering in user code and other library facilities that depend on sort-key generation.

## Risks
Collation is delegated to libc, so the primary risk is mismatch between the facet's stored locale and the one expected by callers. Sort-key and compare behavior can also vary across locale definitions, making portability-sensitive tests important.

## Test/Build Signals
Build signal: DragonFly collation backend. Test signal: locale collation tests comparing ordering and transformed keys under named DragonFly locales are the direct validation.
