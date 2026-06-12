# Research: sources/icecream/tests/messages.cpp

## Purpose
This source is a diagnostics fixture designed to trigger an unused-variable warning in a `.cpp` file that includes a local header.

## Important APIs/Data Structures
- Includes `messages.h`.
- Function `f()` declares an unused local `int unused;`.

## Control Flow
- The function does nothing at runtime; its value is the compile-time warning.

## Dependencies
- `messages.h`.

## Integration Points
- Paired with `messages.h`, which also defines a function with an unused variable, allowing tests of diagnostics from both source and header context.

## Risks
- Warning-based tests depend on compiler warning flags being enabled by the harness.

## Test/Build Signals
- Expected signal is at least one unused-variable warning attributed to this source.
