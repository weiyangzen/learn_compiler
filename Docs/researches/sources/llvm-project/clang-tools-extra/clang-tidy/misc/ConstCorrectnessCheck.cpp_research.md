# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConstCorrectnessCheck.cpp

## Purpose
Implements `misc-const-correctness`, a C++ clang-tidy check that finds local variables and selected parameters that can be made `const`. It can reason about plain values, references, pointer variables as values, and pointer pointees.

## Important APIs/Data Structures
The check uses custom AST matchers for local variables, unnamed variables, template functions, reference spelling, declaration statements, and dependent types. `ConstCorrectnessCheck` stores option booleans controlling analysis, warning, and fix-it behavior plus an `AllowedTypes` regex list. Mutation state is cached in `ScopesCache`, with parameter mutation handled through `FunctionParmMutationAnalyzer` and `ParamMutationAnalyzerMemoized`.

## Control Flow
The constructor reads options and reports a configuration diagnostic if all value/reference/pointer analysis is disabled. `registerMatchers` builds exclusion predicates for const, rvalue reference, template, function pointer, lambda, auto, implicit, and allowed types, then registers function-body local-variable matching and optional parameter matching. `check` classifies the bound variable as value, reference, or pointer/array-of-pointer, deduplicates template instantiations, asks mutation analyzers whether the variable or pointee is mutated, emits diagnostics, and conditionally attaches qualifier fix-its.

## Dependencies
Depends on clang AST matchers, `ExprMutationAnalyzer`, clang-tidy fix-it helpers, matcher utilities, and option list parsing utilities.

## Integration Points
Registered by `MiscTidyModule.cpp` as `misc-const-correctness`. It integrates with clang-tidy options through `storeOptions` and with Clang diagnostics through fix-it insertion helpers for local declarations and function redeclarations.

## Risks
False positives are controlled by many exclusions, but templates, typedefs, multi-declaration statements, pointer pointee mutation, and parameter redeclarations are fragile. Incorrect fix-its could change adjacent declarations, so fix-its are avoided for non-single local declaration statements.

## Test/Build Signals
Build signals are matcher compilation and access to `ExprMutationAnalyzer` APIs. Behavioral tests should cover options, templates, parameter redeclarations, arrays of pointers, allowed types, typedef/using exclusions, and fix-it placement.
