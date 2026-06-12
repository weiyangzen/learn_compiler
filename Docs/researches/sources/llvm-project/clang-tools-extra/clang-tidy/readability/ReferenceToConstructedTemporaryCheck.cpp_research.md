# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ReferenceToConstructedTemporaryCheck.cpp

## Purpose
Implements a diagnostic for reference variables that extend the lifetime of just-constructed temporary objects, suggesting a value variable instead.

## Important APIs/Data Structures
Defines `NotExtendedByDeclBoundToPredicate` and matcher `isExtendedByDeclBoundTo` for `MaterializeTemporaryExpr`, using bound-node removal semantics to keep only temporaries extended by the matched variable declaration.

## Control Flow
The check supports C++ and traverses `TK_AsIs`. `registerMatchers` matches `varDecl` references whose initializer contains a materialized temporary of the referenced type constructed via `cxxTemporaryObjectExpr`, `initListExpr`, or `cxxConstructExpr`. `check` emits a diagnostic at the variable location with the variable and temporary type.

## Dependencies
Uses AST context, AST matchers, materialized temporary APIs, bound node maps, and diagnostics.

## Integration Points
Registered as `readability-reference-to-constructed-temporary`; declared by the paired header.

## Risks
The matcher depends on lifetime-extension metadata (`getExtendingDecl`) and exact type equality with the referenced type. It emits no fix-it because changing reference to value may require source-sensitive edits.

## Test/Build Signals
Tests should cover const references, rvalue references if applicable, init-list temporaries, constructor expressions, non-extended temporaries, and mismatched types.
