# Research: sources/llvm-project/libc/test/src/math/smoke/ScalbnTest.h

## Purpose
Acts as the smoke-test adapter for `scalbn`-style functions.

## Important APIs/Data Structures
The file includes `LdExpTest.h` and the unit-test framework so `scalbn` tests can reuse the `LdExpTestTemplate` behavior.

## Control Flow
No independent runtime control flow is defined here; concrete tests route through the `ldexp` shared test methods.

## Dependencies
Depends directly on `LdExpTest.h` and `test/UnitTest/Test.h`.

## Integration Points
Concrete `scalbn*` tests include this file when their semantics match `ldexp` scaling with an integer exponent argument.

## Risks
Because this is an adapter, any missing coverage or semantic mismatch comes from assuming `scalbn` and `ldexp` should share all tested behavior.

## Test/Build Signals
Build success confirms the adapter exposes the expected shared fixture; runtime signals come from the inherited `LdExpTestTemplate` cases.
