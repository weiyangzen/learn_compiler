# Research: sources/llvm-project/libcxx/test/libcxx/containers/unord/next_prime.pass.cpp

## Purpose
Long test for libc++ internal unordered-container bucket helper `std::__next_prime` over a wide numeric range.

## Important APIs/Data Structures
Includes: `__hash_table`, `cassert`, `cstddef`, `test_macros.h`. Primary API/member references: `at`, `size`, `__next_prime`. Local functions: `is_prime`, `main`.

## Control Flow
The `main` or `test` function builds small test containers, applies the named operation, and validates results with `assert` or `static_assert`; constexpr tests are also executed at runtime where supported.

## Dependencies
Depends on libc++ lit infrastructure and the headers named in the source file. Lit constraints/directives: `REQUIRES: long_tests`.

## Integration Points
This report maps to a libc++ test-suite entry for libc++ `__hash_table` unordered-container internals. It integrates with upstream lit feature selection through file comments, with compile/verify/pass naming conventions, and with shared libc++ test headers when present. Failures point at either public container API conformance or libc++-specific debug, ABI, sanitizer, or diagnostic behavior.

## Risks
Long numeric loops are useful regression coverage but can be slow and are non-portable by design.

## Test/Build Signals
Test mode: runtime pass. Expected signals include `assert(`. Lit directives present: `REQUIRES: long_tests`. A successful signal is clean compilation for compile tests, matching diagnostics for verify tests, or zero process exit after assertions for pass tests.
