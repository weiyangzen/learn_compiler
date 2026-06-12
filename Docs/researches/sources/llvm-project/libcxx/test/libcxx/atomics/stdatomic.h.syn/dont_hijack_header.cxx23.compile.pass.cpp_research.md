# Research: sources/llvm-project/libcxx/test/libcxx/atomics/stdatomic.h.syn/dont_hijack_header.cxx23.compile.pass.cpp

## Purpose
Despite the filename suffix, this pre-C++23 test verifies that including `<atomic>` then `<stdatomic.h>` does not make `_Atomic(int)` become `std::atomic<int>` before C++23.

## Important APIs/Data Structures
Uses `_Atomic(int)`, `std::atomic<int>`, and `std::is_same`.

## Control Flow
The file includes `<atomic>` before `<stdatomic.h>` and statically asserts that the C atomic spelling remains a distinct type.

## Dependencies
Requires C++03 through C++20, excludes no-thread configurations, and XFAILs GCC in those modes because its `<stdatomic.h>` is not C++ friendly.

## Integration Points
Guards the pre-C++23 compatibility boundary where redirecting `<stdatomic.h>` to `<atomic>` would be a breaking change for redeclarations and ABI.

## Risks
It only checks one `_Atomic` instantiation, but that is enough to catch wholesale redirection.

## Test/Build Signals
Compile-time `static_assert(!is_same)` is the primary signal.
