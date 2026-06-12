# Research: sources/llvm-project/libcxx/include/__random/discard_block_engine.h

## Purpose
Implements `std::discard_block_engine`, an engine adaptor that returns only the first `r` values from each block of `p` base-engine outputs.

## Important APIs/Data Structures
Defines `discard_block_engine<_Engine, __p, __r>` with base engine `__e_`, used count `__n_`, constants `block_size` and `used_block`, seed constructors, `operator()`, `discard`, `base`, equality, and stream operators.

## Control Flow
`operator()` discards `p - r` base outputs whenever `__n_ >= r`, resets the count, increments the count, and returns the next base-engine value. Seeding resets both base engine and count.

## Dependencies
Depends on seed-sequence filtering, enable-if, move utilities, `size_t`, `limits`, and stream forward declarations.

## Integration Points
Used by predefined adaptors and public `<random>` engine adaptor APIs.

## Risks
Template static assertions validate `0 < r <= p`, but stream extraction trusts serialized `__n_`. `discard(z)` is linear in `z`.

## Test/Build Signals
Tests should cover block boundaries, seed/reset behavior, serialization preserving count, invalid template parameter rejection, and equality comparisons.
