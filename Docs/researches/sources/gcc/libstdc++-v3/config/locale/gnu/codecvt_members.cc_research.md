# Research: sources/gcc/libstdc++-v3/config/locale/gnu/codecvt_members.cc

## Purpose
Implements the GNU/glibc `codecvt<wchar_t, char, mbstate_t>` specialization using per-thread locale objects and glibc-specific fast paths.

## Important APIs/Data Structures
Defines a small RAII `Guard` that restores the previous locale via `__uselocale`, and implements `do_out`, `do_in`, `do_unshift`, `do_encoding`, `do_always_noconv`, `do_length`, and `do_max_length` for the wide-char codecvt facet.

## Control Flow
Each conversion function constructs a `Guard` for `_M_c_locale_codecvt`. `do_out` prefers `wcsnrtombs` for speed when possible, falling back to per-character `wcrtomb` logic when embedded NULs or partial output make that unsafe. `do_in` similarly uses optimized conversions but falls back to `mbrtowc` loops for precise error/partial handling. Length queries operate on copied state and temporary buffers to avoid mutating caller state on incomplete input.

## Dependencies
Depends on glibc thread-local locale support, `<bits/c++locale_internal.h>`, wide/multibyte conversion primitives, and compiler builtins like `__builtin_alloca`.

## Integration Points
Backs wide/narrow stream transcoding on GNU systems and is tightly coupled to the glibc locale object stored in the facet.

## Risks
The optimized paths improve performance but increase complexity around NUL handling, partial sequences, and state management. Any bug in the fast-path/fallback split could produce incorrect conversion or state corruption.

## Test/Build Signals
Build signal: GNU locale codecvt backend on glibc. Test signal: codecvt conformance tests with embedded NULs, partial multibyte characters, and invalid sequences are especially relevant here.
