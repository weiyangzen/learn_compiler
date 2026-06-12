# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/InsertionPointTests.cpp

## Purpose
This file tests clangd refactoring insertion point selection and declaration insertion edits. It covers namespace insertion, C++ record access sections, access-specifier synthesis, template-declaration handling, and Objective-C interface/implementation `@end` fallback behavior.

## Important APIs/Data Structures
- `insertionPoint()` selects a `SourceLocation` inside a declaration context based on ordered `Anchor` rules.
- `insertDecl()` builds a `tooling::Replacement` for inserting declaration text.
- `Anchor` combines a predicate over `Decl *` with `Anchor::Above` or `Anchor::Below`.
- Local lambdas such as `StartsWith`, `IsMethod`, and `Any` provide anchor predicates.
- The `replacementText` matcher checks generated replacement payloads.
- `Annotations`, `sourceLocToPosition()`, and `offsetToPosition()` convert test markers and edit offsets into comparable LSP positions.

## Control Flow
The generic namespace test builds annotated C++ source, finds namespace `ns`, and checks insertion above/below matching declarations, fallback behavior, chained anchors, and concrete edit offsets. The C++ test builds a class with public/private sections and verifies access-filtered insertion points and generated `protected:` insertion text when no matching section exists. `CXXAccessProtection` covers empty and access-only structs. The Objective-C test builds a `.m` TU and ensures interface and implementation insertion fall back before the right `@end`.

## Dependencies
The test depends on `refactor/InsertionPoint.h`, `TestTU`, `Annotations`, `XRefs`, `Protocol`, `SourceCode`, clang AST declaration classes, LLVM expected-error matchers, and gtest/gmock.

## Integration Points
This suite protects refactoring features that synthesize declarations, especially code actions that add methods, fields, or Objective-C members. It integrates insertion-point logic with clang AST declaration contexts and clangd source-location conversion.

## Risks
- Access-specifier insertion text is exact and can break if formatting policy changes.
- Anchor predicates are intentionally simple; production callers may pass more complex predicates that still rely on the same ordering semantics.
- Objective-C behavior depends on filename/language detection through `TestTU.Filename = "TestTU.m"`.

## Test/Build Signals
Passing tests indicate insertion locations and edit payloads are stable for namespaces, C++ records, and Objective-C declarations. Failures generally point to source-location drift, incorrect fallback placement, or access-section handling regressions.
