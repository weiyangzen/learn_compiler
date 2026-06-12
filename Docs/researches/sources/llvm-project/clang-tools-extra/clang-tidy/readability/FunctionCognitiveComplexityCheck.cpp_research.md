# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/FunctionCognitiveComplexityCheck.cpp

## Purpose
Implements `readability-function-cognitive-complexity`, which computes a Sonar-style cognitive complexity metric for functions and lambdas and reports bodies whose score exceeds a threshold.

## Important APIs/Data Structures
`CognitiveComplexity` records total score and per-increment `Detail` entries. Its `Criteria` bitmask models increments, nesting-level increases, and nesting penalties. `FunctionASTVisitor` derives from `RecursiveASTVisitor`, tracks current nesting, and keeps a stack of logical binary-operator sequence state so `&&`/`||` chains are counted according to transitions.

## Control Flow
`registerMatchers` binds non-defaulted, non-deleted, non-weak function definitions and lambda expressions. In `check`, the visitor traverses either the function declaration as the main analyzed function or the lambda expression. Visitor overrides account for `if`/`else if`/`else`, conditionals, loops, switches, catches, gotos, statement expressions, lambdas, nested methods, blocks, and logical operator sequences. If total complexity exceeds `Threshold`, the check emits a primary diagnostic and optional note diagnostics for every increment.

## Dependencies
Uses Clang AST declarations/statements/expressions, recursive visitors, AST matchers, diagnostics, source locations, LLVM bitmask enum support, `SmallVector`, `std::optional`, and `std::stack`.

## Integration Points
The implementation backs `FunctionCognitiveComplexityCheck.h`. It integrates with clang-tidy configuration options `Threshold`, `DescribeBasicIncrements`, and `IgnoreMacros`, and uses note diagnostics from Clang's diagnostic subsystem.

## Risks
The algorithm intentionally does not implement recursion-cycle complexity. Maintaining parity with the cognitive-complexity specification is sensitive because `if` handling, logical operator sequences, and nested declaration traversal are custom. Macro ignoring is location based and may skip whole statements.

## Test/Build Signals
Tests should verify threshold behavior, detailed notes, macro ignoring, nested functions/lambdas, `else if` behavior, ternary operators, logical chains, and every statement kind that changes nesting or score.
