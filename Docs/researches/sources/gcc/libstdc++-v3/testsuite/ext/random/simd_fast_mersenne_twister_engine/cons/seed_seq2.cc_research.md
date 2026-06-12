# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/simd_fast_mersenne_twister_engine/cons/seed_seq2.cc

## Purpose
This runtime test checks constructor overload selection for `__gnu_cxx::simd_fast_mersenne_twister_engine`, specifically whether a source object is treated as a plain seed value or as a SeedSequence.

## Important APIs/Data Structures
The file defines a custom `seed_seq<T>` with `generate`, `size`, `param`, and an `operator T()` conversion, then instantiates a large `engine_type` alias for `simd_fast_mersenne_twister_engine<uint32_t, ...>`.

## Control Flow
`test01` constructs `seed_seq<unsigned>` and verifies the engine does not call SeedSequence hooks because conversion to the engine result type makes the scalar-seed constructor win. `test02` uses `seed_seq<void*>`, verifies SeedSequence hooks are called, and uses `static_assert` to confirm construction from `const seed_seq<void>&` is rejected.

## Dependencies
It depends on `<ext/random>`, `<testsuite_hooks.h>`, `std::initializer_list`, and type traits such as `std::is_constructible`.

## Integration Points
The test exercises libstdc++ extension random-engine constructor constraints and overload resolution around SeedSequence-compatible user types.

## Risks
Coverage is narrow: it checks constructor dispatch and constness rules, not generated randomness quality or broader state initialization correctness. The test is also target-gated to little-endian systems with fixed-width integer support.

## Test/Build Signals
The file is a `{ dg-do run { target c++11 } }` test with `{ dg-require-cstdint "" }` and `{ dg-require-little-endian "" }`, so success requires runtime execution on a matching target.
