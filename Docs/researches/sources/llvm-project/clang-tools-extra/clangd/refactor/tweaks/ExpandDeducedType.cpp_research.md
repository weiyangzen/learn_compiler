# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/ExpandDeducedType.cpp

## Purpose
Implements the `ExpandDeducedType` tweak, replacing `auto`, implicit abbreviated template `auto`, or `decltype(expr)` with the deduced concrete type when it can be printed as a simple type string.

## Important APIs/data structures
- `class ExpandDeducedType : public Tweak` stores the source `Range` to replace.
- Helpers reject structured bindings, lambdas, and non-type template parameter `auto`.
- Uses `getDeducedType` and `printType` from clangd AST utilities.

## Control flow
`prepare` inspects the selected `TypeLoc`, records valid `AutoTypeLoc`, implicit unconstrained `TemplateTypeParmTypeLoc`, or `DecltypeTypeLoc` ranges, and avoids known invalid cases. `apply` resolves the deduced type, rejects undeduced/dependent/lambda-like or non-simple declarator forms, prints the type with a sentinel declarator, trims the sentinel, and replaces the original type range.

## Dependencies
Depends on `Tweak.h`, clangd AST/printing helpers, Clang `Type`/`TypeLoc`, source manager replacements, LLVM errors, and optional/string utilities.

## Integration points
Registered as a refactor code action. It uses the current selection tree and AST heuristic resolver and returns a single main-file edit.

## Risks
Complex declarators such as function pointers are rejected because replacing only `auto` is insufficient. Dependent types may print poorly and are rejected. Prepare intentionally avoids expensive deduction and only catches obvious lambda cases before apply.

## Test/build signals
Tests should cover plain `auto`, `decltype`, abbreviated parameters, constrained auto rejection, structured bindings, lambda deductions, dependent contexts, function-pointer deductions, and exact token-range replacement.
