# Research: sources/gcc/libstdc++-v3/testsuite/std/format/formatter/basic.cc

## Purpose
Verifies that the BasicFormatter requirements permit a formatter `format` member taking a non-const value reference.

## Important APIs/Data Structures
The key API is the specialization `std::formatter<X, char>` whose `format(X&, format_context&) const` writes `'x'` to the output iterator returned by `ctx.out()`.

## Control Flow
The file defines the formatter, creates a global `X x`, and instantiates `std::format("{}", x)` so compilation succeeds only if the formatter signature is accepted.

## Dependencies
It depends only on `<format>`.

## Integration Points
This is a compile-only conformance check for the formatter requirements libstdc++ imposes on program-defined specializations.

## Risks
Because it does not inspect output, it only proves signature acceptance and basic formatter integration, not broader formatting semantics.

## Test/Build Signals
Compile success under `c++20` is the intended signal.
