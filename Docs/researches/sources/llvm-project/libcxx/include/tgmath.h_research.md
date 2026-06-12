# Research: sources/llvm-project/libcxx/include/tgmath.h

## Purpose
`sources/llvm-project/libcxx/include/tgmath.h` is a C compatibility forwarding header. In C++ it routes users to the libc++ C++ headers, while in C mode it defers to the next system C header when available.

## Important APIs/Data Structures
- Forwards or exposes the standard `tgmath.h` declarations expected by C/C++ compatibility users.
- The main data surface comes from the underlying system C header or the paired libc++ C++ header.

## Control Flow
- The wrapper first selects frozen C++03 headers when requested, otherwise includes libc++ `__config`, marks itself as a system header, and then forwards to either a libc++ C++ header or `include_next` platform header.
- Any C++ compatibility shims are installed after platform declarations so libc++ can correct missing overloads without replacing the C library implementation.

## Dependencies
- Key includes: `ctgmath`, `__cxx03/__config`, `__config`, `cmath`, `complex`, `tgmath.h`.
- Important conditions: `#if defined(__cplusplus) && __cplusplus < 201103L && defined(_LIBCPP_USE_FROZEN_CXX03_HEADERS)`; `#if !defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `#ifdef __cplusplus`.

## Integration Points
- Integrates C compatibility includes with C++ `<complex>` and `<cmath>` facilities.
- Depends on the compiler/system header search path so `include_next` finds the platform C header only in C mode.

## Risks
- Forwarding headers are small but order-sensitive; changing C-vs-C++ branch behavior can expose the wrong namespace or platform declarations.

## Test/Build Signals
- Build signal: successful preprocessing/compilation of translation units that include this header under the relevant language modes and feature macros.
- Test signal: libc++ header tests should verify include self-sufficiency, C++ namespace compatibility, platform fallback behavior, and macro hygiene.
