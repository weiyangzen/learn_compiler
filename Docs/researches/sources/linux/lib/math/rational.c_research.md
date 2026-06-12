# Research: sources/linux/lib/math/rational.c

## Purpose
This file finds the best rational approximation for a given numerator and denominator within maximum numerator and denominator bounds. It is useful for hardware programming and timing code that must approximate ratios using limited register fields.

## Important APIs/Data Structures
The exported API is `rational_best_approximation(unsigned long given_numerator, unsigned long given_denominator, unsigned long max_numerator, unsigned long max_denominator, unsigned long *best_numerator, unsigned long *best_denominator)`. It uses local continued-fraction state arrays for convergents and semiconvergents.

## Control Flow
The function runs a continued-fraction expansion of the input ratio. It computes candidate convergents while checking maximum numerator and denominator constraints, then chooses the closest bounded result and writes it through output pointers.

## Dependencies
It depends on kernel module/export support and the public rational header. It uses unsigned long arithmetic and division.

## Integration Points
The symbol is exported and built when `CONFIG_RATIONAL` selects `rational.o`. The KUnit test in `math/tests/rational_kunit.c` exercises known approximations and boundary cases.

## Risks
The function assumes valid nonzero denominators and output pointers from callers. Large inputs can stress multiplication/comparison logic if changes are made without considering overflow. Tie-breaking behavior matters for hardware users expecting stable approximations.

## Test/Build Signals
`CONFIG_RATIONAL` enables the implementation. `CONFIG_RATIONAL_KUNIT_TEST` builds the KUnit suite, which verifies selected approximation cases.
