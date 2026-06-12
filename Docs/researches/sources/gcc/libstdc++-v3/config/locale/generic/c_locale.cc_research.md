# Research: sources/gcc/libstdc++-v3/config/locale/generic/c_locale.cc

## Purpose
Implements the generic locale backend, which largely supports only the classic `"C"` locale while still providing libstdc++ numeric parsing helpers and locale category metadata.

## Important APIs/Data Structures
Specializes `__convert_to_v` for `float`, `double`, and `long double`, defines internal `_Save_errno` and `__set_C_locale`, and implements `locale::facet::_S_create_c_locale`, `_S_destroy_c_locale`, `_S_clone_c_locale`, `_S_lc_ctype_c_locale`, plus `locale::_S_categories` export wiring.

## Control Flow
Each parser snapshots and switches the process locale to `"C"`, calls `strtof`/`strtod`/`strtold` or `sscanf`, validates full-string consumption, clamps overflow/infinity to finite extrema, sets `failbit` on parse failure, then restores the previous locale. The locale-management functions intentionally only accept `"C"`, set `__cloc` to null, and throw on any other locale name.

## Dependencies
Depends on `<locale>`, `<limits>`, `<cmath>`, `<cerrno>`, global `setlocale`, and optional IEEE finite/infinity helpers.

## Integration Points
This file is the foundation for the entire generic locale backend; all generic facet implementations inherit its classic-locale limitation and category-name export.

## Risks
Global `setlocale` switching is process-wide and therefore not concurrency-friendly. The backend also rejects all named locales by design, so higher-level code must tolerate that limitation or use a richer platform-specific backend instead.

## Test/Build Signals
Build signal: generic locale configuration. Test signal: classic-locale parsing tests, named-locale rejection tests, and ABI compatibility for the exported category array are the meaningful validation points.
