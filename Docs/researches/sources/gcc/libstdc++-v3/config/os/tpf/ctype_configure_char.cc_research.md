# Research: sources/gcc/libstdc++-v3/config/os/tpf/ctype_configure_char.cc

## Purpose
This file implements TPF-specific `std::ctype<char>` initialization by extracting the C locale's character tables from the C library and wiring them into the libstdc++ facet. Unlike simpler ports, it actively swaps `LC_CTYPE` to `"C"` so the facet can capture classic tables independent of the process's current locale.

## Important APIs / Data Structures
- `ctype<char>::classic_table()` temporarily sets `LC_CTYPE` to `"C"` and returns `*__ctype_b_loc()`.
- Both constructors repeat the locale-save, switch-to-`"C"`, and restore sequence to initialize `_M_toupper`, `_M_tolower`, and `_M_table` from `__ctype_*_loc` accessors.
- `_M_c_locale_ctype` is set via `_S_get_c_locale()`, preserving the associated C locale handle.
- `_M_widen` and `_M_narrow` caches are inherited from the facet implementation but are not explicitly zeroed here because this target path relies on the base layout and locale handle setup shown in the constructors.

## Control Flow
- `classic_table()` reads the current locale string with `setlocale(LC_CTYPE, NULL)`, copies it, switches to `"C"`, grabs the table pointer, restores the original locale, and returns the captured table.
- Constructors follow the same pattern, then initialize the upper/lower conversion tables and selected classification table before storing the C locale handle.
- Scalar and range `do_toupper` / `do_tolower` use direct lookup through `_M_toupper` and `_M_tolower`.

## Dependencies
- Includes `<locale>`, `<cstdlib>`, and `<cstring>`.
- Depends on `setlocale`, `LC_CTYPE`, `__ctype_b_loc`, `__ctype_toupper_loc`, and `__ctype_tolower_loc`.
- Relies on libstdc++ facet internals such as `_M_table`, `_M_toupper`, `_M_tolower`, and `_M_c_locale_ctype`.

## Integration Points
- Pairs with `tpf/ctype_base.h` for mask meanings and `tpf/ctype_inline.h` for fast classification methods.
- Ensures the TPF `std::ctype<char>` facet reflects the classic C locale tables even if the process locale is different during construction.
- Affects all higher-level standard library code that depends on `std::ctype<char>`.

## Risks
- The repeated `setlocale` mutation changes process-global locale state temporarily, which is inherently risky in multithreaded or signal-heavy contexts.
- The code assumes `setlocale(LC_CTYPE, NULL)` returns a stable string that can be copied and restored verbatim.
- Failures in locale switching or missing `__ctype_*_loc` symbols would break facet initialization.

## Test / Build Signals
- Build-time signal is availability of the TPF locale accessors and `setlocale` interface.
- Runtime signal should come from tests that construct locales under non-`"C"` settings and verify classification still matches the classic facet when expected.
- Concurrency-sensitive failures may be hard to detect without stress tests because the risky behavior is process-global and transient.
