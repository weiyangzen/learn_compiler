# Research: sources/icecream/tests/messages.h

## Purpose
This header is a diagnostics fixture intended to generate warnings from within an included header rather than only from the main source file.

## Important APIs/Data Structures
- Include guard `MESSAGES_H`.
- Inline-like function definition `g()` with unused local variable `unused`.

## Control Flow
- No meaningful runtime behavior; compilation under warning flags should emit an unused-variable diagnostic.

## Dependencies
- Included by `messages.cpp`.

## Integration Points
- Lets the test harness verify whether diagnostics from included headers are preserved and reported correctly.

## Risks
- Header-defined functions can be sensitive to multiple inclusion in larger tests, though the include guard prevents duplicate definitions per TU.

## Test/Build Signals
- Expected compiler warning points into the header file.
