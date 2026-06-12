# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerRandom.h

## Purpose

`FuzzerRandom.h` defines libFuzzer's deterministic pseudo-random generator wrapper. It provides a small API around `std::minstd_rand` for integral random values used by mutation, corpus selection, and shuffling.

## Important APIs and Data Structures

- `class Random : public std::minstd_rand` stores the seeded PRNG state.
- `Rand<T>()` returns an integral random value.
- `RandBool()` returns a random boolean-like value.
- `operator()(T n)` returns a value in `[0, n)`, returning `0` for zero.
- `operator()(T From, T To)` returns a value in the inclusive range `[From, To]`.
- `SkewTowardsLast(size_t n)` uses a square-root transform to bias toward larger indexes.

## Control Flow

Mutation and corpus code seed one `Random` instance, then pass it to helpers and standard algorithms. Calls are deterministic for a seed, which is necessary for reproducibility and custom mutator contracts.

## Dependencies

The header depends on `<random>` and `<cmath>`, and uses type traits/assertions available through common C++ headers in the including translation units.

## Integration Points

`MutationDispatcher` uses `Random` for all mutator choices and byte/index values. Corpus scheduling and data-flow initialization also receive the same generator.

## Risks

Modulo reduction introduces bias, which is acceptable for mutation heuristics but should not be treated as statistically uniform. `operator()(From, To)` asserts `From < To`, so callers must validate ranges. Determinism depends on preserving call order.

## Test and Build Signals

Signals include repeatable mutation sequences under fixed seeds, valid bounds for all returned indexes, and successful use with `std::shuffle` through the inherited generator interface.
