# Research: sources/linux/include/linux/prime_numbers.h

## Purpose
Declares prime-number helpers used by generic kernel code that needs primality tests or iteration over prime values.

## Important APIs/Data Structures
The exported APIs are `is_prime_number()`, `next_prime_number()`, `for_each_prime_number()`, and `for_each_prime_number_from()`. There are no structs; the interface operates on `unsigned long`.

## Control Flow
The iteration macros expand to `for` loops. `for_each_prime_number()` starts at `2`; `for_each_prime_number_from()` starts at the caller-supplied value and repeatedly assigns `prime = next_prime_number(prime)` until `prime > max`.

## Dependencies
Depends only on `linux/types.h` for boolean and integer types.

## Integration Points
Used by allocators, hash sizing, tests, or math helpers that want prime bucket counts or validation without open-coding the iteration.

## Risks
The macro comments state that `max` should be below `ULONG_MAX`, and `from` should be less than `max`, to ensure termination. Bad callers can create infinite loops or overflow-sensitive behavior.

## Test/Build Signals
Useful checks are compile coverage of macro users and unit-style tests around boundary values: `0`, `1`, `2`, composite numbers, primes, and values near `ULONG_MAX`.
