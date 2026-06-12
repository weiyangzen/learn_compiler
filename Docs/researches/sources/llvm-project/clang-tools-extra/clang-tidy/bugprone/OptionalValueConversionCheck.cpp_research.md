# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/OptionalValueConversionCheck.cpp

## Purpose
Implements detection of code that dereferences an optional-like object to obtain a value and then immediately constructs or passes it back into an optional-like type, which can reintroduce disengaged-state bugs and unnecessary conversions.

## Important APIs/Data Structures
Defines `hasCleanType`, lists known smart-pointer factories, and uses configurable `OptionalTypes` and `ValueMethods`. Match bindings include `expr`, `optional-type`, `value-type`, `op-call`, and `member-call`.

## Control Flow
The constructor parses configured type and method regex lists. `getCheckTraversalKind` returns `TK_AsIs`. `registerMatchers` recognizes optional dereference by `operator*`, configured member calls such as `value`/`get`, and `std::move` around those dereferences when used in optional construction, `make_optional`, smart pointer factory calls, or single-argument calls. `check` warns and emits fix-it notes to remove `*` or remove `.value()`/`.get()` while preserving arrow member access with an inserted `*` when needed.

## Dependencies
Depends on lexer utilities, matcher utilities, options utilities, `ASTContext`, `ASTMatchFinder`, `ASTMatchers`, and `<array>`. It uses regex name matching and token-based fix-it removal.

## Integration Points
Integrated as a configurable C++17-or-later AST check for optional-like APIs from standard, Abseil, and Boost by default. Options let projects add or remove optional/value spellings.

## Risks
Fix-its must preserve syntax around member calls and arrow expressions. Broad `OptionalTypes` or `ValueMethods` regexes can overmatch project APIs; underconfigured lists can miss custom optional types.

## Test/Build Signals
Tests should cover `std::optional`, Abseil/Boost defaults, custom configured types, `*opt`, `opt.value()`, `opt->value()`-like forms, `std::move`, `make_optional`, smart pointer factories, unevaluated contexts, and fix-it text. Build signals include traversal-kind and lexer utility compatibility.
