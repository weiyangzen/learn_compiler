# Research: sources/gcc/libgo/go/strconv/testdata/testfp.txt

## Purpose
This file is a floating-point conversion fixture set for `strconv` tests. It records inputs and expected formatted outputs for decimal-to-binary and binary-to-decimal conversion edge cases, especially hard rounding boundaries derived from Paxson’s IEEE conversion stress cases.

## Important APIs/Data Structures
There are no code APIs in the file. The important structure is the four-field line format documented in the header:
- `type`: `float32` or `float64`
- `format`: C `printf`-style verb such as `%b` or `%.17e`
- `input`: decimal scientific notation or binary scientific notation (`NpE`)
- `output`: expected formatted string

The file is also partitioned by comment headers describing stress-case tables and their rounding relationship to half-ULP boundaries.

## Control Flow
The file is declarative. A consumer is expected to:
1. Skip blank lines and comments.
2. Parse each remaining line into four fields.
3. Convert the input to the requested floating type.
4. Format the value with the requested verb/precision.
5. Compare the formatted result against the expected output string.

The dataset covers both conversion directions: decimal input to binary `%b` output and binary input to decimal `%e` output.

## Dependencies
- A parser in the surrounding `strconv` test suite that understands this exact four-field format.
- Floating-point formatting/parsing code with support for both standard decimal formatting and Go’s `%b` binary scientific notation semantics.
- IEEE-754 assumptions, especially for 24-bit and 53-bit mantissa behavior.

## Integration Points
- Used as shared testdata for `strconv` floating-point parsing/formatting regression tests.
- The table annotations and TODO notes make it a curated corpus rather than an ad hoc fuzz dump, so test code likely treats it as a canonical fixture.

## Risks
- The file is specification-dense and silent about parser implementation details, so consumers must already know the contract.
- Edge cases near half-ULP boundaries are notoriously brittle across formatting algorithm changes.
- Some entries were manually adjusted from the cited paper for IEEE single-precision denormal handling, so the file embeds domain knowledge that can be lost in refactors.

## Test/Build Signals
- Header comments explicitly define the input grammar and cite the origin of difficult cases.
- Coverage spans both `float32` and `float64`, multiple precisions, and both sides of the half-ULP threshold, signaling regression coverage for rounding correctness rather than performance.
