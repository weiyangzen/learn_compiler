# Research: sources/linux/lib/math/gcd.c

## Purpose
This file implements the greatest common divisor helper for unsigned long values using binary GCD algorithms. It avoids expensive division and provides a reusable kernel math primitive.

## Important APIs/Data Structures
The exported API is `gcd(unsigned long a, unsigned long b)`. The file defines `efficient_ffs_key` as a static branch defaulting true and, when supported, a private `binary_gcd` implementation that uses `__ffs` to normalize powers of two efficiently.

## Control Flow
`gcd` first handles zero inputs by returning `a | b`. If efficient find-first-set support is enabled and the static branch is likely, it dispatches to `binary_gcd`. Otherwise it isolates the lowest common power-of-two factor and iterates with shifts, swaps, and subtraction until the values converge.

## Dependencies
It depends on `linux/kernel.h`, `linux/gcd.h`, and `linux/export.h`. Compile-time behavior is affected by `CONFIG_CPU_NO_EFFICIENT_FFS`; runtime path selection is affected by the static key.

## Integration Points
The function is exported with `EXPORT_SYMBOL_GPL`, so GPL-compatible kernel code can use it. `lcm.c` builds on `gcd` for least-common-multiple calculations. The KUnit test in `math/tests/gcd_kunit.c` validates representative cases.

## Risks
Performance varies by architecture depending on `__ffs` efficiency. Infinite-loop safety depends on correct zero handling and convergence in the subtraction logic. Inputs near `ULONG_MAX` need correct shift behavior and are included in tests.

## Test/Build Signals
The object is always built by the math Makefile. `CONFIG_GCD_KUNIT_TEST` builds `gcd_kunit.o`, which checks zero, equal, coprime, ordinary, and maximum unsigned long values.
