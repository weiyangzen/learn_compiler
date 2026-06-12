# Research: sources/llvm-project/libc/test/src/stdlib/strtoint64_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/strtoint64_test.cpp` adapts the internal `strtointeger<int64_t>` support routine to the shared `StrtolTest` suite.

## Important APIs/Data Structures
The important local API is a test-only `strtoll(const char *, char **, int)` inside `LIBC_NAMESPACE_DECL`, returning `int64_t` via `internal::strtointeger<int64_t>`. The file then instantiates `STRTOL_TEST` for the adapter.

## Control Flow
Control flow sends the common invalid-base, decimal, base-sweep, hexadecimal, and automatic-base tests into the internal parser with a fixed 64-bit signed result type.

## Dependencies
Dependencies are `hdr/stdint_proxy.h`, `src/__support/libc_errno.h`, `macros/config.h`, `src/__support/str_to_integer.h`, `StrtolTest.h`, and `Test.h`. CMake links internal conversion support and errno.

## Integration Points
It integrates parser coverage independent of platform `long` size and public wrapper details.

## Risks
Risks include interpreting results as internal parser behavior, not public ABI behavior. Extremely large inputs beyond the shared helper remain sampled rather than exhaustive.

## Test/Build Signals
Build signal: the fixed-width adapter compiles. Test signal: all shared conversion cases pass with 64-bit signed limits and correct errno/end-pointer behavior.
