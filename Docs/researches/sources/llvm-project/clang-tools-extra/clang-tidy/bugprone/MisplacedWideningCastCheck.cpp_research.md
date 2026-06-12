# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/MisplacedWideningCastCheck.cpp

## Purpose
Implements detection of casts that widen only after arithmetic has already been performed in a narrower type. It warns that the cast may be ineffective or should be applied to an operand before the calculation.

## Important APIs/Data Structures
Uses matcher bindings `Cast` and `Calc`. The option `CheckImplicitCasts` controls whether implicit casts are included. Helper logic compares builtin type widths and signedness with routines such as `getMaxCalculationWidth` and `isFirstWider`.

## Control Flow
The constructor reads options, `registerMatchers` attaches the cast matcher to calls, assignments, comparisons, returns, and variable initializers, and `check` evaluates whether the cast destination is wider than the calculation type. It emits one diagnostic when the cast is suspicious.

## Dependencies
Depends on `ASTContext` and `ASTMatchFinder`. It uses cast expressions, binary operators, conditional operators, builtin type kinds, and integer width queries.

## Integration Points
Integrated as a configurable AST check. The `CheckImplicitCasts` option expands the matcher surface from explicit casts to compiler-inserted casts.

## Risks
Width reasoning over builtin types can miss semantic overflow cases involving typedefs, user-defined numeric types, or overloaded operators. Enabling implicit casts may significantly increase warning volume.

## Test/Build Signals
Tests should cover arithmetic `+`, `-`, `*`, shifts, casts in assignments/calls/returns/comparisons, implicit-cast option behavior, signedness differences, same-width casts, and templates. Build signals include builtin type kind coverage and matcher compilation.
