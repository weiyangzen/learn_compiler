# Research: sources/linux/lib/math/prime_numbers_private.h

## Purpose
This private header shares prime-number internals between the prime-number implementation and its tests. It intentionally exposes enough structure for KUnit validation without making these details a general public API.

## Important APIs/Data Structures
It defines `struct primes` with `last`, `sz`, and `bits[]` fields. It also defines the callback type `primes_fn` and declares `with_primes(void *ctx, primes_fn fn)` and `slow_is_prime_number(unsigned long x)`.

## Control Flow
The header has no runtime control flow. It establishes the callback shape used by `with_primes`, where the implementation invokes a caller-provided function with the current prime table.

## Dependencies
It depends on kernel boolean types and the surrounding include environment. The concrete storage and locking rules are implemented in `prime_numbers.c`.

## Integration Points
`prime_numbers.c` includes this header for its internal type declarations, and `math/tests/prime_numbers_kunit.c` includes it to inspect cached prime data. This is a test-facing internal integration point rather than a stable external interface.

## Risks
Because tests include private layout, changing `struct primes` requires coordinated updates to both implementation and tests. External users should not rely on this header as a supported ABI.

## Test/Build Signals
The header is compile-validated when `prime_numbers.o` or `prime_numbers_kunit.o` is built. The KUnit test provides the strongest signal that the exposed layout still matches implementation behavior.
