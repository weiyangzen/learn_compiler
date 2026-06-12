# Research: sources/llvm-project/libc/test/src/stdlib/strtoint32_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/strtoint32_test.cpp` adapts the internal `strtointeger<int32_t>` support routine to the shared `StrtolTest` suite.

## Important APIs/Data Structures
The important local API is a test-only `strtol(const char *, char **, int)` defined inside `LIBC_NAMESPACE_DECL`, returning `int32_t` by calling `internal::strtointeger<int32_t>`. The file then expands the same `STRTOL_TEST` harness used by public functions.

## Control Flow
Control flow routes macro-generated `strto*` tests through the local adapter so the internal parser can be tested independently of the public `long` ABI width.

## Dependencies
Dependencies are `hdr/stdint_proxy.h`, `src/__support/libc_errno.h`, `macros/config.h`, `src/__support/str_to_integer.h`, `StrtolTest.h`, and `Test.h`. CMake links internal conversion support and errno.

## Integration Points
It integrates shared integer parser coverage for a fixed 32-bit signed return type, catching bugs that might be hidden when `long` is 64-bit.

## Risks
Risks include shadowing the name `strtol` inside the test namespace, so failures should be interpreted as internal parser behavior rather than the public `strtol` wrapper. Coverage is still constrained by `StrtolTest.h`.

## Test/Build Signals
Build signal: the adapter compiles and links internal parser support. Test signal: the shared `strto*` matrix passes with 32-bit signed overflow boundaries.
