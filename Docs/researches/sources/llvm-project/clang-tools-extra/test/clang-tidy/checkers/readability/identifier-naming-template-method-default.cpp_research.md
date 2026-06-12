# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-template-method-default.cpp

## Purpose
This test checks naming defaults on templated declarations. It verifies that `DefaultCase` applies where no more specific category is configured, while configured class, function, global variable, method, and type-alias rules take priority.

## Important APIs/Data Structures
Fixtures include macro `BadMacro`, class `Foo` with templated methods `doStuff` and `DoStuff`, free function templates, class templates `GoodClass` and `badClass`, variable templates, alias templates, and global `BadGlobal`.

## Control Flow
No runtime control flow is meaningful. The checker walks template declarations and decides whether each identifier is a method, function, class, global variable, type alias, or default identifier.

## Dependencies
The file depends on `%check_clang_tidy`, C++20-or-later mode, and inline check options including `DefaultCase`, `ClassCase`, `FunctionCase`, `GlobalVariableCase`, `MethodCase`, `TypeAliasCase`, and `TypeAliasSuffix`.

## Integration Points
It integrates template declaration handling with naming option fallback. It is a compact companion to the larger default and comprehensive identifier-naming tests.

## Risks
Template-specific AST nodes can be misclassified as generic identifiers, causing the default rule to override specific categories. Alias template suffix handling is another sensitive area.

## Test/Build Signals
Expected diagnostics and fixes show `BadMacro` becoming `bad_macro`, methods/functions becoming camelBack, classes CamelCase, aliases lower_case with `_t`, and globals camelBack.
