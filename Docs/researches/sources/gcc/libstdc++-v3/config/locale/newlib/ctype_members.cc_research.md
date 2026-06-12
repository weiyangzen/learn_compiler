# Research: sources/gcc/libstdc++-v3/config/locale/newlib/ctype_members.cc

## Purpose
Implements newlib-specific `ctype_byname<char>` plus the `ctype<wchar_t>` classification and conversion backend used by libstdc++ locale support.

## Important APIs/Data Structures
- `ctype_byname<char>` replaces the locale handle for non-`C` and non-`POSIX` names.
- `ctype<wchar_t>::_M_convert_to_wmask` maps libstdc++ masks to `wctype` categories.
- Wide virtuals `do_is`, `do_scan_is`, `do_scan_not`, `do_toupper`, `do_tolower`, `do_widen`, `do_narrow`, and `_M_initialize_ctype` are implemented here.
- `_M_bit`, `_M_wmask`, `_M_widen`, and `_M_narrow` are the key facet tables.

## Control Flow
- `ctype_byname<char>` starts from the default narrow facet and swaps in a named locale only when needed.
- `_M_convert_to_wmask` handles direct one-to-one cases and adds special handling for newlib’s compact encoding where `xdigit` and `print` are composite masks.
- Wide classification iterates a bounded set of mask bits and calls `iswctype` to build booleans or mask vectors.
- Widen/narrow use cached ASCII tables when possible and fall back to `wctob`.
- `_M_initialize_ctype` precomputes the reversible widen/narrow mapping.

## Dependencies
- `<locale>`, `<cstdlib>`, `<cstring>`, `<cstdio>`, and newlib wide-character APIs such as `wctype`, `iswctype`, `towupper`, `towlower`, and `wctob`.

## Integration Points
- Complements the OS-level `config/os/newlib/ctype_*` files, which provide the narrow `ctype<char>` base.
- Used whenever libstdc++ performs wide-character classification or named-locale ctype construction on newlib.

## Risks
- Composite-mask handling is backend-specific and easy to regress if newlib changes its encoding.
- Non-ASCII narrowing fidelity depends on `wctob`.
- Locale swapping in `ctype_byname<char>` assumes the underlying locale helpers are reliable.

## Test/Build Signals
- Build-time coverage requires the newlib locale backend and `_GLIBCXX_USE_WCHAR_T` for the wide path.
- High-value tests cover composite masks, ASCII widen/narrow initialization, and named-locale construction.
