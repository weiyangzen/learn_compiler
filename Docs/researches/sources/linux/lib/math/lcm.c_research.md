# Research: sources/linux/lib/math/lcm.c

## Purpose
This file implements least common multiple helpers for unsigned long values. It provides both a zero-aware wrapper and a nonzero-only variant.

## Important APIs/Data Structures
The exported APIs are `lcm(unsigned long a, unsigned long b)` and `lcm_not_zero(unsigned long a, unsigned long b)`. There are no persistent data structures.

## Control Flow
`lcm` returns zero if either operand is zero. Otherwise it calls `lcm_not_zero`, which computes `a / gcd(a, b) * b` to reduce overflow risk compared with multiplying first.

## Dependencies
It depends on `linux/gcd.h` for `gcd`, plus export support. Correctness is tied to the GCD helper in `gcd.c`.

## Integration Points
The functions are exported with GPL-only visibility and are always built by the math Makefile. Kernel users can choose `lcm_not_zero` when inputs are guaranteed nonzero.

## Risks
The reduced-order multiplication can still overflow `unsigned long`; no saturation or error is reported. `lcm_not_zero` assumes nonzero inputs, so callers must enforce the contract.

## Test/Build Signals
There is no listed direct KUnit test for `lcm.c`, but it builds unconditionally with the math library. Indirect confidence depends on `gcd` tests and callers.
