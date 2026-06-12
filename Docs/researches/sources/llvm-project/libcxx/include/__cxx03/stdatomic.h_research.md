# Research: sources/llvm-project/libcxx/include/__cxx03/stdatomic.h

## Purpose
C compatibility forwarding header for `<stdatomic.h>` in the libc++ C++03 include tree. It makes C atomic declarations available when the platform provides them and leaves implementation semantics to the C library/compiler. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `T`, `std`.

Representative declarations include: `template<class T>`; `using std-atomic = std::atomic<T>;`; `using std::memory_order`; `using std::memory_order_relaxed`; `using std::memory_order_consume`.

Local/preprocessor macros include: `_LIBCPP___CXX03_STDATOMIC_H`, `_Atomic`, `ATOMIC_BOOL_LOCK_FREE`, `ATOMIC_CHAR_LOCK_FREE`, `ATOMIC_CHAR16_T_LOCK_FREE`, `ATOMIC_CHAR32_T_LOCK_FREE`, `ATOMIC_WCHAR_T_LOCK_FREE`, `ATOMIC_SHORT_LOCK_FREE`.

Compiler/internal builtin hooks referenced: `__has_include_next`.

## Control Flow
Control flow is preprocessor-driven: include-next/system header selection, macro push/pop hygiene, and conditional declarations depend on libc++ configuration macros and C library availability.

## Dependencies
`<__cxx03/__config>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`.

## Integration Points
Sits at the boundary between libc++ C++ headers and the platform C library. Include order, macro cleanup, and module annotations determine how it composes with both C and C++ translation units.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix; system-header forwarding is sensitive to platform C library and module configuration.

## Test/Build Signals
include guard present; best validated by header self-containment and platform C compatibility tests.
