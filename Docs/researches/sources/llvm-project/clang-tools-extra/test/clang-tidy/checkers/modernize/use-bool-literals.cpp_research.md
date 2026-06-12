# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-bool-literals.cpp

## Purpose
This file tests `modernize-use-bool-literals` with macro diagnostics enabled. It verifies replacement of integer literals used in bool contexts with `true` or `false` across declarations, casts, calls, assignments, returns, and ternaries.

## Important APIs/Data Structures
The fixtures include bool globals, explicit bool casts, macros for true/false-like values, macro-dependent casts, class `FooClass` with bool members and initializer lists, bool function calls, template-related non-bool examples, assignments, and conditional operators.

## Control Flow
The checker runs with `IgnoreMacros: false`. It emits diagnostics for literal bool conversions even when the literal is reached through macro expansion, while preserving macro definitions themselves in fixes.

## Dependencies
The source is self-contained and depends on clang-tidy's semantic detection of bool conversion contexts and macro expansion reporting.

## Integration Points
It integrates with macro-aware diagnostics, initializer rewrites, function argument rewrites, assignment rewrites, and ternary expression rewrites. It acts as the positive counterpart to the ignore-macros variant.

## Risks
Macro-enabled diagnostics can be noisy or unactionable if the fix cannot rewrite the macro definition. The checker must also avoid rewriting integer literals in template-dependent non-bool contexts or already-correct bool literals.

## Test/Build Signals
The `RUN` line configures `modernize-use-bool-literals.IgnoreMacros: false`. Passing requires warnings at the expected literal sites and fixes that replace only safe written tokens with `true` or `false`.
