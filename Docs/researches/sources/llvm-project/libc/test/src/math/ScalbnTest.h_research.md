# Research: sources/llvm-project/libc/test/src/math/ScalbnTest.h

## Purpose
Connects scalbn-style tests to the existing ldexp test template so scalbn variants reuse exponent-scaling coverage.

## Important APIs/Data Structures
- `LIST_SCALBN_TESTS(T, func)` aliases `LdExpTestTemplate<T>` as `LlvmLibcScalbnTest`.
- The macro registers special-number, powers-of-two, overflow, underflow-to-zero, and normal-operation tests.

## Control Flow
A source file including this header expands the macro with a target function; each generated `TEST_F` forwards the function pointer to a corresponding `LdExpTestTemplate` method.

## Dependencies
- Includes observed directly: `LdExpTest.h`, `test/UnitTest/Test.h`.
- MPFR operations referenced: None observed in this file..

## Integration Points
This header is consumed by per-function test sources that include it and expand its `LIST_*` macros with a concrete `LIBC_NAMESPACE` math entrypoint. It provides test registration but no standalone test binary by itself.

## Risks
- The behavior is only as complete as `LdExpTest.h`, which is included but outside this work item. Because all tests are macro-generated, signature mismatch errors surface at compile time rather than in this header.
- Because the file is template/macro based, many failures are detected only when a consuming test instantiates the fixture.

## Test/Build Signals
- Compile signal: consumers instantiate the template and generated `TEST_F` cases without signature or type errors.
- Runtime signal: generated tests compare function outputs with MPFR matchers under the rounding modes requested by the fixture.
- No standalone executable is defined by this header alone.
