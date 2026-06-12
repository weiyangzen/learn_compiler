# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/AddConstTest.cpp

## Purpose

This file tests `utils::fixit::addQualifierToVarDecl` for adding `const` to variable declarations. It verifies both left and right qualifier policies and both value and pointee targets across builtins, aliases, `auto`, `decltype`, arrays, references, pointers, tag types, macros, templates, and Objective-C pointer types.

## Important APIs and Data Structures

- `ConstTransform<QualifierTarget, QualifierPolicy>` is a local `ClangTidyCheck` that matches `varDecl(hasName("target"))`.
- `addQualifierToVarDecl(*D, *Result.Context, Qualifiers::Const, CT, CP)` produces an optional `FixItHint`.
- Type aliases `PointeeLTransform`, `PointeeRTransform`, `ValueLTransform`, and `ValueRTransform` instantiate the transform matrix.
- `runCheckOnCode` from `ClangTidyTest.h` applies the check and returns rewritten code.

## Control Flow

Every test builds a snippet containing a variable named `target`, runs one or more transform variants, and compares the rewritten string. The cases are grouped by syntax and semantic category: value-like declarations, arrays, references, pointer chains, function and member pointers, tag declarations, macro locations, templates and dependent returns, specialized templates, and Objective-C object/interface pointers.

## Dependencies

The file includes `FixItHintUtils.h`, `ClangTidyDiagnosticConsumer.h`, `ClangTidyTest.h`, AST matcher headers, Clang tooling, GoogleTest, and `<optional>`. It depends on the clang-tidy test harness and Clang source-location handling for fix-it insertion points.

## Integration Points

This is a utility-level regression suite for fix-it generation used by clang-tidy checks that add qualifiers. It validates behavior before higher-level checks consume the utility.

## Risks

The suite is exact-text heavy and sensitive to whitespace, qualifier placement rules, and Clang's spelling locations. Macro and template cases are high risk because fix-its may be impossible or semantically ambiguous. Some syntax forms intentionally produce no useful pointee transformation but still test current behavior.

## Test and Build Signals

The many `TEST(...)` cases build into `ClangTidyTests`. Passing tests signal that const qualifier insertion still works for a broad set of declaration spellings and language modes supported by the harness.
