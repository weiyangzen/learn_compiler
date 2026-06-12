# Research: sources/llvm-project/libc/test/src/string/memcpy_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/string/memcpy_test.cpp` tests LLVM libc's `memcpy` for copy correctness and, on Linux non-full builds, bounded memory access.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::memcpy(void *, const void *, size_t)`. A local `Adaptor` maps `cpp::span` helper calls to raw pointers; optional `ProtectedPages` checks guard against reads or writes outside the requested range.

## Control Flow
`SizeSweep` randomizes a source buffer and verifies copies for sizes 0 through 399. `CheckAccess` maps protected pages, tests bottom- and top-aligned source/destination pointers for sizes below 1024, and relies on page faults to catch over-access. A null-pointer death test is enabled when null checks are compiled in.

## Dependencies
Dependencies are signal macros, `memory_check_utils.h`, config and OS property macros, `src/string/memcpy.h`, `Test.h`, and conditionally `memory_utils/protected_pages.h`. CMake links `libc.src.string.memcpy`.

## Integration Points
It integrates public `memcpy` with both semantic copy checks and platform-specific access-bound checks for optimized implementations.

## Risks
Risks include `memcpy` overlap remaining undefined and therefore untested. Protected-page coverage is unavailable in full builds or non-Linux targets, so vectorized boundary bugs may be configuration-dependent.

## Test/Build Signals
Build signal: target compiles with or without protected-page support according to macros. Test signal: randomized copies match source for all swept sizes and protected-page cases do not fault.
