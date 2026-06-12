# Research: sources/gcc/libstdc++-v3/config/locale/gnu/ctype_members.cc

## Purpose
Implements GNU/glibc-specific `ctype` behavior, using glibc locale internals for fast narrow classification and per-locale wide-character operations.

## Important APIs/Data Structures
Rebinds `_M_toupper`, `_M_tolower`, and `_M_table` from the glibc locale object when a named locale is installed, and defines wide `ctype` helpers such as `_M_convert_to_wmask`, case conversion, classification, widen/narrow, and `_M_initialize_ctype`.

## Control Flow
When switching locale, the facet recreates `_M_c_locale_ctype` and then repoints its cached glibc classification tables to `__ctype_b`, `__ctype_toupper`, and `__ctype_tolower`. Wide classification uses `__wctype_l` and `__iswctype_l`, including a fast special case for the common `_M_bit[5]` path. Narrow/widen operations use cached tables when possible and otherwise temporarily install the facet locale with `__uselocale`. Initialization seeds mask tables, widening tables, and ASCII narrowing cache state.

## Dependencies
Depends on glibc locale internals exposed through `__locale_t` and GNU-specific functions declared in `c++locale_internal.h`.

## Integration Points
Backs `std::ctype` on GNU systems and gives libstdc++ faster access to glibc's internal classification tables than the generic backend can provide.

## Risks
This file is tightly coupled to glibc internal locale layout, so ABI drift in libc is the main maintenance risk. Incorrect rebinding of `_M_table`/case tables would break a wide range of character operations.

## Test/Build Signals
Build signal: GNU/glibc ctype backend. Test signal: locale-sensitive ctype tests, especially for installed named locales and wide/narrow round-trips, are the important checks.
