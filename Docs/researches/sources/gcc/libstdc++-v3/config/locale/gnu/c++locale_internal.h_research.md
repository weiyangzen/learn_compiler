# Research: sources/gcc/libstdc++-v3/config/locale/gnu/c++locale_internal.h

## Purpose
Provides GNU/glibc-specific internal locale declarations and the catalog registry used by the `messages` facet implementation.

## Important APIs/Data Structures
Declares external wrappers such as `__nl_langinfo_l`, `__strcoll_l`, `__strxfrm_l`, `__newlocale`, `__freelocale`, `__duplocale`, and `__uselocale`. Defines `Catalog_info` and the `Catalogs` class with `_M_add`, `_M_erase`, and `_M_get` protected by `__gnu_cxx::__mutex`.

## Control Flow
Most of the file is declaration-only, but the `Catalog_info` constructor duplicates the domain string and stores the `locale`, while its destructor frees the domain. The `Catalogs` class is a shared state container that later source files use to allocate catalog IDs and look up message domains/locales.

## Dependencies
Depends on glibc locale APIs, `<langinfo.h>`, `<vector>`, `<string.h>`, and `<ext/concurrence.h>` for locking.

## Integration Points
This header underpins the GNU locale backend, especially collation, codecvt, and message-catalog support. The message facet sources depend directly on the catalog registry defined here.

## Risks
The file encodes glibc-specific ABI assumptions, so it is not portable across arbitrary libc implementations. The catalog registry also introduces shared mutable state that must remain properly synchronized.

## Test/Build Signals
Build signal: GNU/glibc locale backend selection. Test signal: successful compilation against glibc and message-catalog tests exercising concurrent open/close/get operations are the relevant checks.
