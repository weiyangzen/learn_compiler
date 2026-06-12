# Research: sources/llvm-project/libc/src/__support/math/common_constants.h

## Purpose
Provides shared logarithm and exponential lookup tables/constants used by multiple math support algorithms.

## Important APIs/Data Structures
Defines `LOG_2_HI`, `LOG_2_LO`, `LOG_COEFFS[6]`, reciprocal tables `R`/`RD`/`CD`, log tables `LOG_R`, `LOG2_R`, `LOG_R_DD`, and exponential tables `S2`, `R2`, `S3`, `S4`, `EXP_M1`, `EXP_M2`.

## Control Flow
No executable control flow is present. Consumers index these tables during range reduction and polynomial reconstruction for log, log2, exp, and related functions.

## Dependencies
Depends only on config macros and `NumberPair<double>`.

## Integration Points
This header is a constants hub for math backends. Although many consumers are outside this work item, listed headers with log/exp-style helpers are conceptually aligned with these tables.

## Risks
The risks are data transcription, table alignment and size assumptions in consumers, and accidental ABI/build impact from changing inline constexpr arrays.

## Test/Build Signals
Build signals are successful inclusion and constexpr initialization. Behavioral tests belong to all consumers: log/exp/sinh/cosh style tests, table-index boundary cases, and high-precision comparisons.
