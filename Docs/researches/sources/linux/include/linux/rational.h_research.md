# Research: sources/linux/include/linux/rational.h

## Purpose
This header declares a helper for finding bounded rational approximations, commonly used for hardware programming where numerator and denominator fields have limited width.

## Important APIs/data structures
The single API is `rational_best_approximation(given_numerator, given_denominator, max_numerator, max_denominator, best_numerator, best_denominator)`. It returns the best numerator/denominator pair through output pointers under caller-supplied maxima.

## Control flow
Callers provide a target fraction and maximum representable numerator and denominator. The implementation computes a close approximation and writes the selected pair to the output locations.

## Dependencies
The header has no includes and relies on `unsigned long` only. Consumers are expected to provide valid pointers and nonzero denominators as required by the implementation contract.

## Integration points
Clock, PLL, timer, display, and device drivers use this helper to convert requested rates or ratios into register-programmable fractions.

## Risks
The output quality and overflow behavior depend on the implementation handling large `unsigned long` inputs. Callers must enforce meaningful maxima and avoid zero denominators where the implementation cannot recover.

## Test/build signals
Signals include driver builds that use the helper, unit tests comparing exact and approximate ratios, edge cases with small maxima, large input values, and exact representable fractions.
