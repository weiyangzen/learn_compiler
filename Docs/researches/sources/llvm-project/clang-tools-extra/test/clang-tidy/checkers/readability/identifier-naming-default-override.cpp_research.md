# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-default-override.cpp

## Purpose
This clang-tidy lit test verifies that `readability-identifier-naming.DefaultCase` supplies a fallback naming rule while more specific rules still override it. The file intentionally mixes badly named macros, namespaces, aliases, globals, structs, fields, template parameters, functions, arguments, and locals.

## Important APIs/Data Structures
The test uses simple C++ declarations rather than production APIs. Key fixtures are `MyMacro`, namespace `MyNamespace`, alias `MyAlias`, global `MyGlobal`, `struct MyStruct`, and template function `MyFunction`. A second namespace block contains already lower-case entities plus a template parameter that must still use the specific `TemplateParameterCase`.

## Control Flow
There is no runtime control flow beyond returning a local variable from `MyFunction`. The meaningful flow is clang-tidy's classification order: macro definitions and template parameters use explicit options, while otherwise unspecified identifier kinds fall through to `DefaultCase: lower_case`.

## Dependencies
The file depends on `%check_clang_tidy`, FileCheck comments, and clang-tidy configuration passed inline through `-config`. It also passes `-fno-delayed-template-parsing` to keep template diagnostics stable.

## Integration Points
This test integrates with LLVM's clang-tools-extra test suite and specifically the `readability-identifier-naming` checker. It documents how default naming policy interacts with specialized per-kind settings.

## Risks
The main risk is option precedence regression: a broad default rule could accidentally mask explicit macro or template-parameter rules. Fix-it propagation is also sensitive because declaration renames must update later references.

## Test/Build Signals
The `RUN:` line invokes `%check_clang_tidy`. Expected `CHECK-MESSAGES` diagnostics and `CHECK-FIXES` replacements are the pass/fail signals.
