# Research: sources/gcc/libstdc++-v3/config/os/hpux/os_defines.h

## Purpose
Applies HP-UX-wide ABI, libc, and workaround macros for libstdc++.

## Important APIs/Data Structures
- Defines `_SB_CTYPE_MACROS`, declares `strtoll`/`strtoull` aliases for HP-UX naming quirks, conditionally sets `_GLIBCXX_VTABLE_PADDING`, `_LIBUNWIND_STD_ABI`, `_GLIBCXX_GTHREAD_USE_WEAK 0`, `_GLIBCXX_USE_WEAK_REF 0`, `_GLIBCXX_HAVE_BROKEN_STRTOLD`, and `_GLIBCXX_HAVE_BROKEN_VSNPRINTF`.

## Control Flow
- No runtime logic; this is preprocessor and declaration policy.

## Dependencies
- Depends on HP-UX architecture macros and libc naming conventions.

## Integration Points
- Affects broad library ABI and libc interaction beyond locales.

## Risks
- Dense workaround headers like this are ABI-sensitive and easy to regress during cleanup.

## Test/Build Signals
- Build verification should include architecture-specific compile/link coverage and stdio/thread edge cases.
