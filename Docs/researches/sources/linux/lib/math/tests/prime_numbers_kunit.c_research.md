# Research: sources/linux/lib/math/tests/prime_numbers_kunit.c

## Purpose
This file defines KUnit tests for the prime-number helper library. It verifies prime iteration, primality behavior, and the internal cached prime table.

## Important APIs/Data Structures
The test includes `../prime_numbers_private.h`, so it can inspect `struct primes`. `dump_primes` iterates through the bitmap-backed table. `prime_numbers_test` uses `next_prime_number`, `is_prime_number`, and `with_primes`.

## Control Flow
The main test walks expected prime values and checks that `next_prime_number` and `is_prime_number` agree. It then calls `with_primes` to inspect the current table. The suite exit hook calls `primes_exit` indirectly in the same translation unit context to clean up expanded state.

## Dependencies
It depends on KUnit, the public prime-number declarations, and the private prime-number header. It is built under `CONFIG_PRIME_NUMBERS_KUNIT_TEST`, with the implementation enabled by the prime-number library configuration.

## Integration Points
The suite name is `math-prime-numbers`. It is wired through the math tests Makefile and directly validates internals that ordinary callers cannot see.

## Risks
Using private internals makes the test sensitive to layout changes in `struct primes`. Cleanup behavior must match the implementation’s allocation/RCU lifetime expectations.

## Test/Build Signals
Passing KUnit output indicates public prime APIs and the cached table representation remain consistent for the tested range.
