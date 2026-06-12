# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseDesignatedInitializersCheck.cpp

## Purpose
Implements `modernize-use-designated-initializers`, adding field designators to aggregate initializer lists.

## Important APIs/Data Structures
Uses `InitListExpr`, `CXXRecordDecl`, `DesignatedInitExpr`, and `utils::getUnwrittenDesignators`. `Designators` caches a source-location-to-field-name map.

## Control Flow
The matcher finds aggregate or POD record initializer lists that are not fully designated, optionally excluding single-element aggregates, records with field-bearing bases, and `std::array`. `check` obtains the syntactic initializer, verifies enough designator data exists, and either emits one diagnostic for a fully undesignated list or per-expression diagnostics for partially designated lists, inserting `.<field>=` before each eligible initializer.

## Dependencies
Depends on designated-initializer utilities, AST declarations/expressions/statements, diagnostics, lexer, and AST matchers.

## Integration Points
Registered as `modernize-use-designated-initializers`. Options are `IgnoreSingleElementAggregates`, `RestrictToPODTypes`, `IgnoreMacros`, `StrictCStandardCompliance`, and `StrictCppStandardCompliance`.

## Risks
Correctness depends on `getUnwrittenDesignators` matching the syntactic initializer order. Base classes with fields and `std::array` are excluded to avoid invalid or misleading designators. Language support varies by C/C++ standard and strictness options.

## Test/Build Signals
Tests should cover fully undesignated and partially designated lists, macros, single-element option, POD restriction, base classes, `std::array`, C99/C++20 gates, and non-strict standard modes.
