# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/InsertionPoint.h

## Purpose
Declares a small insertion-location API for refactoring code that needs to add declarations to declaration contexts or C++ class bodies.

## Important APIs/data structures
- `struct Anchor` combines a declaration predicate with `Direction` (`Above` or `Below`).
- `insertionPoint(const DeclContext&, ArrayRef<Anchor>)` computes a location using ordered anchors.
- `insertDecl(StringRef, const DeclContext&, ArrayRef<Anchor>)` returns a `tooling::Replacement`.
- C++ class overloads accept `std::vector<Anchor>` plus an `AccessSpecifier`.

## Control flow
Callers define a prioritized list of anchors, often matching constructors, methods, or any declaration. Generic APIs choose a location or edit in a `DeclContext`. C++ class APIs refine matching to declarations with the desired access and can create a missing access section.

## Dependencies
Includes `DeclCXX.h`, `Specifiers.h`, and `clang/Tooling/Core/Replacement.h`. The API uses LLVM `ArrayRef`/`Expected` types and C++ `std::function` predicates.

## Integration points
This header is consumed by tweak implementations that synthesize members or Objective-C methods. It acts as a shared boundary between code-generation tweaks and low-level AST/source-location handling.

## Risks
Anchor predicates are caller supplied and must avoid expensive work because insertion can be used during tweak application. The comment says predicates need not handle `TemplateDecl`s, which is an important contract with the implementation.

## Test/build signals
Build signal is inclusion by clangd refactor/tweak sources. Tests should verify the public contract rather than implementation details: ordered anchors, before/after block behavior, class access selection, and `Expected` errors for impossible edits.
