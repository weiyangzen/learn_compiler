# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/ExtractFunctionTests.cpp

## Purpose
This file tests the `ExtractFunction` tweak, which extracts a selected statement range into a new function or method and replaces the original code with a call.

## Important APIs/data structures
It uses `TWEAK_TEST(ExtractFunction)`, `Context` modes (`Function` and `File`), `Header`, `ExtraArgs`, edited-file maps, and gMock matchers. Tested structures include local variables, references, const values, methods, out-of-line methods, headers, nested classes, constexpr/consteval/static members, namespaces, return statements, loops, switches, macros, and overloaded operators.

## Control flow
Availability tests reject unsupported selections such as expressions, lambdas, partial statements, selected compound function bodies, templates, uncertain returns, and control-flow exits without an extracted parent. Apply tests compare exact source rewrites: new function signature generation, parameter ordering/reference qualification, call replacement, header declaration insertion for out-of-line methods, return propagation, and extraction from macro arguments.

## Dependencies
It depends on `TweakTesting.h`, gtest/gmock, and clangd source-rewrite/AST-analysis support.

## Integration points
The tweak integrates selection analysis, data-flow-like parameter discovery, return/control-flow analysis, header/source editing, method context detection, and C++ type/name qualification.

## Risks
Extraction can easily change semantics if parameter passing, const/reference handling, control-flow transfer, return values, or class/static/constexpr qualifiers are wrong. Header/source split edits and nested syntactic contexts add further risk.

## Test/build signals
Passing indicates `ExtractFunction` rejects unsafe selections and produces exact expected rewrites for file-level functions, methods, cross-file declarations, control-flow cases, and operator-containing extracted blocks.
