# Research: sources/llvm-project/libcxx/include/stdlib.h

## Purpose
`sources/llvm-project/libcxx/include/stdlib.h` is a libc++ wrapper for a C library header. It imports the platform C declarations and adds libc++ C++ compatibility shims where the platform header is incomplete or not const-correct.

## Important APIs/Data Structures
- Imports platform C utility declarations, then adds C++ overload shims for `abs` and `div` families.
- Undefines function-like macros for `abs`, `labs`, `llabs`, `div`, `ldiv`, and `lldiv` before exposing overload-friendly C++ names.

## Control Flow
- The wrapper first selects frozen C++03 headers when requested, otherwise includes libc++ `__config`, marks itself as a system header, and then forwards to either a libc++ C++ header or `include_next` platform header.
- Any C++ compatibility shims are installed after platform declarations so libc++ can correct missing overloads without replacing the C library implementation.

## Dependencies
- Key includes: `__cxx03/stdlib.h`, `__config`, `stdlib.h`, `__math/abs.h`.
- Important conditions: `#if defined(__cplusplus) && __cplusplus < 201103L && defined(_LIBCPP_USE_FROZEN_CXX03_HEADERS)`.

## Integration Points
- Integrates libc++ headers with the host C library by preserving platform declarations while adding libc++ compatibility where needed.
- Downstream C++ wrappers and modules depend on this header to expose stable names and avoid macro/prototype conflicts.

## Risks
- The behavior is highly platform-sensitive because `include_next`, system macros, and C library prototype quality determine what libc++ must patch.
- Changing guard placement or macro undefinition order can break repeated inclusion or C++ overload resolution.

## Test/Build Signals
- Build signal: successful preprocessing/compilation of translation units that include this header under the relevant language modes and feature macros.
- Test signal: libc++ header tests should verify include self-sufficiency, C++ namespace compatibility, platform fallback behavior, and macro hygiene.
