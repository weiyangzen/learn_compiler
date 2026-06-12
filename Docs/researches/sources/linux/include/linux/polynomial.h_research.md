# Research: sources/linux/include/linux/polynomial.h

## Purpose
Declares a small polynomial evaluation interface for integer calibration or conversion tables.

## Important APIs/data structures
`struct polynomial_term` describes one term with `deg`, `coef`, `divider`, and `divider_leftover`. `struct polynomial` stores a `total_divider` and a flexible array of terms, where the last term must have degree zero. `polynomial_calc()` evaluates the polynomial for a `long data` input.

## Control flow
Callers define a static or allocated `struct polynomial` with ordered terms and pass it to `polynomial_calc()`, which computes the scaled result according to per-term and total dividers.

## Dependencies
This header has no external includes and relies only on core C integer types.

## Integration points
Likely consumers are drivers that need deterministic integer polynomial conversion without floating point, such as sensor, power, or thermal calibration code.

## Risks
Term arrays must be terminated by a degree-zero term; otherwise evaluation can overrun. Large coefficients, inputs, or degrees can overflow `long`, and divider values must be chosen carefully.

## Test/build signals
Compile users that provide static polynomial descriptors. Unit tests should cover constant-only, multi-term, divided, negative coefficient, and overflow-boundary inputs.
