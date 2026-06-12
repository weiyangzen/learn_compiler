# Research: sources/llvm-project/libcxx/src/hash.cpp

## Purpose
This file implements `std::__next_prime`, the internal helper used by libc++ hash tables to choose prime bucket counts, plus overflow checking for the search.

## Important APIs and Data Structures
The exported internal API is `size_t __next_prime(size_t n)`. It uses static tables `small_primes`, `indices`, and `increments`. `small_primes` covers values up to 211; `indices` represents residues modulo 210 that are not divisible by 2, 3, 5, or 7; `increments` advances through those residues during trial division.

## Control Flow
For small inputs, `__next_prime` lower-bounds in `small_primes`. For larger inputs, it checks overflow limits, maps the input onto the first candidate of the form `210*k + residue`, then loops candidates. Each candidate is trial-divided first by small primes from 11 upward, then by generated potential primes until the divisor exceeds the square root condition `q < p` or `q < i`. If divisible, control jumps to the next candidate.

## Dependencies
The file includes `<__hash_table>`, `<algorithm>`, and `<stdexcept>`. Overflow failures call `std::__throw_overflow_error`.

## Integration Points
`__hash_table` uses prime bucket counts for rehashing and growth policy. The behavior here affects unordered container load distribution, rehash limits, and overflow diagnostics.

## Risks
The algorithm relies on table consistency between `indices` and `increments`. Overflow bounds are platform-width-specific and must remain below the largest representable prime search range. Trial division is potentially expensive for very large inputs, but the modulo-210 residue filter reduces candidate density.

## Test and Build Signals
Tests should verify exact outputs for zero, small primes, composites, boundary values near 210, large composites, and overflow thresholds on 32-bit and 64-bit `size_t`. Container tests should also exercise rehashing and reserve paths that call `__next_prime`.
