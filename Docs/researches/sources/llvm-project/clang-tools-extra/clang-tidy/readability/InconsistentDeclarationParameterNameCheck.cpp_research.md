# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/InconsistentDeclarationParameterNameCheck.cpp

## Purpose
Implements `readability-inconsistent-declaration-parameter-name`, which finds functions whose redeclarations use different parameter names and optionally fixes declarations from the definition's referenced parameter names.

## Important APIs/Data Structures
The custom matcher `hasOtherDeclarations` filters functions with redeclarations. `DifferingParamInfo` records source and other names, replacement range, and whether a fix-it is valid. `InconsistentDeclarationInfo` groups differing parameters by redeclaration location. Helper containers are `SmallVector` instances optimized for a small number of parameters and redeclarations.

## Control Flow
`registerMatchers` binds function declarations with redeclarations. `check` skips declarations already seen, chooses a parameter source declaration, finds inconsistent redeclarations, respects `IgnoreMacros`, then formats diagnostics differently for template specializations, definitions, or declaration-only sets. `markRedeclarationsAsVisited` suppresses duplicate reports for the same redeclaration group.

## Dependencies
Uses Clang AST matchers, `FunctionDecl` redeclaration APIs, source-manager ordering, fix-it hints, and LLVM algorithms.

## Integration Points
Backs `InconsistentDeclarationParameterNameCheck.h`. The check integrates with clang-tidy options `IgnoreMacros` and `Strict`, and with Clang redeclaration chains.

## Risks
Fix-its are deliberately conservative: they require a definition source parameter, a referenced source parameter, and non-specialization context. Non-strict name matching allows prefixes/suffixes and empty names, which can hide differences. Template specializations and parameter packs stop some comparisons early.

## Test/Build Signals
Tests should cover strict and non-strict matching, definitions vs declarations, unreferenced definition parameters, macros, templates, specializations, parameter packs, and multiple redeclaration ordering.
