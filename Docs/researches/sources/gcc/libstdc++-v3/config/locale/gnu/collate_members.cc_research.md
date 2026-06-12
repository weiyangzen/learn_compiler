# Research: sources/gcc/libstdc++-v3/config/locale/gnu/collate_members.cc

## Purpose
Implements GNU/glibc locale-aware `collate` operations using per-locale glibc compare and transform functions.

## Important APIs/Data Structures
Defines `collate<char>::_M_compare`, `collate<char>::_M_transform`, and the corresponding wide-character methods using `__strcoll_l`, `__strxfrm_l`, `__wcscoll_l`, and `__wcsxfrm_l`.

## Control Flow
Each compare delegates directly to the locale-specific glibc routine and normalizes the result sign. Transform methods request collation keys from glibc for later ordering.

## Dependencies
Depends on `<bits/c++locale_internal.h>` for the glibc function declarations and locale object type.

## Integration Points
Used by GNU `std::collate` facets and therefore by any locale-aware sorting/comparison done through libstdc++ facets on glibc systems.

## Risks
Correctness is mostly delegated to glibc, but the facet must carry the right locale object. Cross-libc portability is intentionally absent because the backend uses GNU-specific entry points.

## Test/Build Signals
Build signal: GNU/glibc collation backend. Test signal: locale-specific ordering tests on glibc locales are the direct validation.
