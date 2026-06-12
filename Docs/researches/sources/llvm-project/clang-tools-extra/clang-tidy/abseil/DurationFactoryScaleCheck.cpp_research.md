# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationFactoryScaleCheck.cpp

## Purpose
`DurationFactoryScaleCheck.cpp` detects duration factory calls that encode unit conversion inside the argument and suggests a more appropriate Abseil factory or `absl::ZeroDuration()`.

## Important APIs/Data Structures
Important APIs are local `getScaleForFactory()`, `getValue()`, `getNewScaleSingleStep()`, `getNewScale()`, `registerMatchers()`, `check()`, plus `isLiteralZero()` and `getDurationFactoryForScale()` from `DurationRewriter`.

## Control Flow
The matcher binds duration factory calls whose first argument is zero, a scalar functional cast from an init list, multiplication by an integer/float literal, or division by a float literal. `check()` skips macro calls/arguments, first rewrites literal zero to `absl::ZeroDuration()`, maps the original factory to a scale, computes whether multiplication/division reaches another duration scale, and replaces the entire call with the new factory applied to the remaining expression.

## Dependencies
It depends on Clang AST matchers, AST context, function declarations, integer/floating literals, tooling fix-it text extraction, optional tuple scale calculations, and shared duration rewriter helpers.

## Integration Points
The check is registered as `abseil-duration-factory-scale` and shares scale enum/factory naming conventions with other Abseil duration checks.

## Risks
Scaling logic only recognizes specific adjacent unit factors and loops until an exact multiplier of 1.0 is reached. Floating equality and approximate double values can affect recognition. Macro arguments are skipped. The division branch shadows `NewScale`/`Remainder` locally but emits its own diagnostic inside that branch.

## Test/Build Signals
Test signals include `absl::Seconds(0)` to `absl::ZeroDuration()`, `absl::Seconds(1000 * x)` to `absl::Milliseconds(x)`, reciprocal division cases, no change for unrecognized factors, and no macro edits.

