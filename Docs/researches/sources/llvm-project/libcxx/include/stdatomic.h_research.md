# Research: sources/llvm-project/libcxx/include/stdatomic.h

## Purpose
`sources/llvm-project/libcxx/include/stdatomic.h` is a libc++ wrapper for a C library header. It imports the platform C declarations and adds libc++ C++ compatibility shims where the platform header is incomplete or not const-correct.

## Important APIs/Data Structures
- In C++23 mode, defines `_Atomic(T)` as `::std::atomic<T>` after including `<atomic>` and `<version>`.
- Re-exports memory order constants, atomic aliases, free functions, flag operations, fences, and lock-free constants into the global C header namespace via `using std::...`.

## Control Flow
- The wrapper first selects frozen C++03 headers when requested, otherwise includes libc++ `__config`, marks itself as a system header, and then forwards to either a libc++ C++ header or `include_next` platform header.
- Any C++ compatibility shims are installed after platform declarations so libc++ can correct missing overloads without replacing the C library implementation.

## Dependencies
- Key includes: `__cxx03/stdatomic.h`, `__config`, `atomic`, `version`, `stdatomic.h`.
- Important conditions: `#if defined(__cplusplus) && __cplusplus < 201103L && defined(_LIBCPP_USE_FROZEN_CXX03_HEADERS)`.

## Integration Points
- Integrates libc++ headers with the host C library by preserving platform declarations while adding libc++ compatibility where needed.
- Downstream C++ wrappers and modules depend on this header to expose stable names and avoid macro/prototype conflicts.

## Risks
- The C++23-only bridge must track the standard atomics surface exactly; missing `using` declarations produce module/header divergence.
- Lock-free and character-type aliases are feature-macro dependent, so unsupported platforms must remain guarded.

## Test/Build Signals
- Build signal: successful preprocessing/compilation of translation units that include this header under the relevant language modes and feature macros.
- Test signal: libc++ header tests should verify include self-sufficiency, C++ namespace compatibility, platform fallback behavior, and macro hygiene.
