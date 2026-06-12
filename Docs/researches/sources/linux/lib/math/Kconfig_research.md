# Research: sources/linux/lib/math/Kconfig

## Purpose
This Kconfig fragment declares optional math-library features that can be built into the kernel or as modules. It controls the CORDIC fixed-point trigonometry helper, generic polynomial evaluator, prime-number generator, and rational approximation helper.

## Important APIs/Data Structures
The relevant configuration symbols are `CORDIC`, `POLYNOMIAL`, `PRIME_NUMBERS`, and `RATIONAL`. `CORDIC` and `PRIME_NUMBERS` include prompts and help text; `POLYNOMIAL` and `RATIONAL` are silent tristate symbols intended to be selected by users that need those helpers.

## Control Flow
Kconfig does not execute runtime control flow. During configuration, selected symbols become `CONFIG_*` values. The companion math `Makefile` uses those values to decide whether to compile `cordic.o`, `polynomial.o`, `prime_numbers.o`, and `rational.o`.

## Dependencies
This file depends on the kernel Kconfig language and is included from a higher-level library Kconfig. No explicit `depends on` relationships are declared in this subset, so availability is controlled primarily by menu inclusion and other symbols selecting these options.

## Integration Points
The symbols integrate directly with `sources/linux/lib/math/Makefile`. They also gate module metadata in the implementation files because tristate symbols can produce loadable modules for helpers such as CORDIC and prime-number generation.

## Risks
Silent tristate symbols can be hard to discover if no caller selects them. Adding dependencies here without updating callers could silently drop objects from the build. Because `CORDIC` and `PRIME_NUMBERS` are user-visible, prompt/help wording affects configurability.

## Test/Build Signals
Build validation is visible through object inclusion: enabling `CONFIG_CORDIC`, `CONFIG_POLYNOMIAL`, `CONFIG_PRIME_NUMBERS`, or `CONFIG_RATIONAL` should cause the matching `.o` file to appear in the math library build. No KUnit tests are declared directly here.
