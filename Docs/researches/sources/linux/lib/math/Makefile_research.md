# Research: sources/linux/lib/math/Makefile

## Purpose
This Makefile defines which math library objects are always built and which are gated by configuration symbols. It is the build bridge between Kconfig options, runtime helper implementations, test modules, and KUnit test subdirectories.

## Important APIs/Data Structures
The key build variables are `obj-y` and `obj-$(CONFIG_...)`. Always-built objects are `div64.o`, `gcd.o`, `lcm.o`, `int_log.o`, `int_pow.o`, `int_sqrt.o`, and `reciprocal_div.o`. Optional objects are `cordic.o`, `polynomial.o`, `prime_numbers.o`, `rational.o`, `test_div64.o`, and `test_mul_u64_u64_div_u64.o`. The `tests/` subdirectory is always descended into through `obj-y += tests/`.

## Control Flow
Kbuild evaluates this file during compilation. It unconditionally schedules the core integer math helpers and conditionally schedules feature modules and test modules based on the current `.config`.

## Dependencies
The file depends on Kbuild conventions and on configuration symbols defined in math or wider kernel Kconfig files, including `CONFIG_CORDIC`, `CONFIG_POLYNOMIAL`, `CONFIG_PRIME_NUMBERS`, `CONFIG_RATIONAL`, `CONFIG_TEST_DIV64`, and `CONFIG_TEST_MULDIV64`.

## Integration Points
It integrates implementation files with kernel builds and sends control to `sources/linux/lib/math/tests/Makefile` for KUnit objects. The optional test modules exercise division paths when enabled, while KUnit tests are controlled in the nested Makefile.

## Risks
Build coverage can be misleading because the tests directory is always visited, but individual KUnit objects are still controlled by their own symbols. Removing an object from `obj-y` would break exported helpers used by other kernel code. Adding an object without a matching Kconfig symbol or dependency may create unresolved references.

## Test/Build Signals
The primary signal is Kbuild object selection. A successful core build should compile all `obj-y` math helpers. Enabling test symbols should add `test_div64.o` or `test_mul_u64_u64_div_u64.o`, and KUnit symbols should add objects from `tests/`.
