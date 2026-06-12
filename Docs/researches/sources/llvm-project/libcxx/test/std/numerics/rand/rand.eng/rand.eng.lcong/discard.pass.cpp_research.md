# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.eng/rand.eng.lcong/discard.pass.cpp

## Purpose
- This file is a libc++ linear congruential engine test for `std::linear_congruential_engine`, focused on discard(z) state advancement.

## Important APIs/Data Structures
- Primary API under test: `std::linear_congruential_engine`.
- Important standard-library names used directly include `std::linear_congruential_engine`.
- The test creates local aliases such as `typedef std::linear_congruential_engine<T, 16807, 0, 2147483647> E;`; `typedef std::linear_congruential_engine<T, 48271, 0, 2147483647> E;`; `typedef std::linear_congruential_engine<T, 48271, 123465789, 2147483647> E;` to keep template-heavy checks readable.
- Header surface exercised by this file includes `<random>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
- Execution is organized around `rand0`, `rand`, `other`, `main`, with `main` invoking the concrete cases when this is a run test.
- The test advances one engine by repeated `operator()`, advances another with `discard`, and asserts that subsequent outputs stay synchronized.
- Observable checks in this file include 7 runtime `assert` checks.

## Dependencies
- Direct includes are `<random>`, `<cassert>`, `"test_macros.h"`.

## Integration Points
- Integrates with engine state transition, seeding, equality/serialization, and trait surfaces for `std::linear_congruential_engine`.
- The file is part of a cluster that checks constructor, seed, discard, result type, and known-value behavior for the same engine family.

## Risks
- The main risk is accidental API drift: constructor explicitness, result types, parameter defaults, equality, or min/max values can change while compiling successfully elsewhere.

## Test/Build Signals
- Lit classification: `compile-and-run pass test` based on the filename suffix.
- No explicit lit `UNSUPPORTED`, `REQUIRES`, or `XFAIL` directive appears in this file.
- Primary pass signal is successful compilation plus 7 runtime assertions.
