# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.eng/rand.eng.sub/eval.pass.cpp

## Purpose
- This file is a libc++ subtract-with-carry engine test for `std::subtract_with_carry_engine`, focused on default call operator and generated values.

## Important APIs/Data Structures
- Primary API under test: `std::subtract_with_carry_engine`.
- Important standard-library names used directly include `std::ranlux24_base`, `std::ranlux48_base`.
- Header surface exercised by this file includes `<random>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
- Execution is organized around `test1`, `test2`, `main`, with `main` invoking the concrete cases when this is a run test.
- The test constructs an engine/distribution pair, repeatedly generates samples, checks every generated value against the requested bounds, then compares aggregate moments such as mean, variance, skew, and kurtosis against uniform-distribution expectations.
- Observable checks in this file include 6 runtime `assert` checks.

## Dependencies
- Direct includes are `<random>`, `<cassert>`, `"test_macros.h"`.

## Integration Points
- Integrates with engine state transition, seeding, equality/serialization, and trait surfaces for `std::subtract_with_carry_engine`.
- The file is part of a cluster that checks constructor, seed, discard, result type, and known-value behavior for the same engine family.

## Risks
- Statistical checks can be sensitive to generator algorithm changes, sample count, or overly tight tolerances even when outputs remain within bounds.

## Test/Build Signals
- Lit classification: `compile-and-run pass test` based on the filename suffix.
- No explicit lit `UNSUPPORTED`, `REQUIRES`, or `XFAIL` directive appears in this file.
- Primary pass signal is successful compilation plus 6 runtime assertions.
