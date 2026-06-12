# Research: sources/gcc/libstdc++-v3/config/locale/gnu/c_locale.cc

## Purpose
Implements the GNU/glibc locale backend, including locale-aware numeric parsing, locale object management, and the shared catalog registry used by `messages` facets.

## Important APIs/Data Structures
Specializes `__convert_to_v` for floating types using `__strtof_l`, `__strtod_l`, and `strtold_l`/`__strtold_l`; implements `locale::facet::_S_create_c_locale`, `_S_destroy_c_locale`, `_S_clone_c_locale`, `_S_lc_ctype_c_locale`; defines `_CatalogIdComp` and the `Catalogs` destructor, `_M_add`, `_M_erase`, and `_M_get` methods.

## Control Flow
Numeric parsing delegates to glibc locale-specific conversion functions and translates invalid or infinite results into libstdc++ `failbit` behavior. Locale management wraps `__newlocale`, `__duplocale`, and `__freelocale`, throwing on unsupported names or cloning failures. The catalog registry protects `_M_infos` with a scoped mutex, assigns monotonically increasing catalog IDs, erases entries with `lower_bound`, and returns stored `Catalog_info` pointers for later message lookups.

## Dependencies
Depends on glibc locale APIs, `<langinfo.h>`, `<algorithm>`, `<limits>`, `<backward/auto_ptr.h>`, and the declarations from `c++locale_internal.h`.

## Integration Points
Serves as the core runtime for all GNU locale-specific facet implementations, especially the message backend which relies on the catalog registry.

## Risks
This file mixes locale-object management and shared catalog state, so both resource leaks and synchronization bugs are plausible failure modes. The use of `auto_ptr` and manual vector ownership also reflects older code patterns that require careful maintenance.

## Test/Build Signals
Build signal: compiled for glibc-based locale backends. Test signal: named-locale creation, numeric parsing edge cases, and message catalog open/close concurrency tests are the relevant validation points.
