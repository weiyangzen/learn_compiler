# Research: sources/linux/lib/math/prime_numbers.c

## Purpose
This file implements a simple prime-number library mainly intended for testing. It can answer primality checks, find the next prime, and expand an internal sieve-like cache on demand.

## Important APIs/Data Structures
The exported APIs are `with_primes`, `slow_is_prime_number`, `next_prime_number`, and `is_prime_number`. The central data structure is `struct primes`, declared in `prime_numbers_private.h`, with `last`, `sz`, and a bitmap of composite state. The file maintains a static small-primes seed, an RCU-protected global `primes` pointer, and a mutex protecting expansion.

## Control Flow
Fast paths read the current primes table under RCU. If the table is large enough, `is_prime_number` and `next_prime_number` consult it directly. If not, expansion allocates a larger table, clears multiples, publishes the new table with RCU assignment, and frees old storage after a grace period. Slow helper functions perform trial division and next-prime scanning without the cache.

## Dependencies
It depends on kernel bitmap, mutex, RCU, allocation, module, and prime-private header support. Build inclusion is controlled by `CONFIG_PRIME_NUMBERS`.

## Integration Points
The public functions are exported for test modules and other kernel code that selects the library. `with_primes` gives tests controlled access to the current table. The KUnit suite includes the private header to inspect table contents.

## Risks
Expansion must preserve RCU safety and avoid publishing incomplete tables. Bitmap sizing and last-prime boundaries must stay synchronized. This is a simple generator for testing, not a high-performance arbitrary-precision primality library.

## Test/Build Signals
`CONFIG_PRIME_NUMBERS` builds the library. `CONFIG_PRIME_NUMBERS_KUNIT_TEST` builds `prime_numbers_kunit.o`, which checks prime iteration and validates table contents through `with_primes`.
