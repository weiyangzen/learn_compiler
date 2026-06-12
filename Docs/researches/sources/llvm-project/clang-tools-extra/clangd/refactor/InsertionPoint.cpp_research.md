# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/InsertionPoint.cpp

## Purpose
Implements clangd helpers for choosing source locations where generated declarations should be inserted. The implementation supports generic declaration contexts and C++ class contexts with access-specifier awareness.

## Important APIs/data structures
- `insertionPoint(const DeclContext&, ArrayRef<Anchor>)` scans declarations and returns the anchor-derived `SourceLocation`.
- `insertDecl(StringRef, const DeclContext&, ArrayRef<Anchor>)` creates a zero-length `tooling::Replacement`.
- C++ overloads filter anchors by `AccessSpecifier` and may synthesize an access label.
- Private helpers include `insertionDecl`, `beginLoc`, `endLoc`, and `getAccessAtEnd`.

## Control flow
`insertionDecl` iterates non-implicit decls, unwraps `TemplateDecl`, applies the anchor predicate, and chooses the declaration before which code should be inserted. `Anchor::Above` returns the first matching declaration in a matching block, except access specifiers are treated as anchors to insert below. `Anchor::Below` returns the first declaration after a matching block, or null to mean end of context. Public `insertionPoint` tries anchors in order and falls back to invalid. `insertDecl` falls back to context end and rejects cross-file insertions. The C++ overload appends a broad fallback anchor, then inserts at the correct access section or at the class end with a new `public:`, `protected:`, or `private:` label as needed.

## Dependencies
Depends on Clang AST declaration classes, Objective-C container declarations for `@end`, template declarations, raw comments, source manager file checks, `clang::tooling::Replacement`, and clangd logging/error helpers.

## Integration points
Used by tweaks that generate class or container members, including C++ memberwise constructors and Objective-C initializer declarations. Its file-sameness checks protect multi-file tweak effects from accidentally writing generated code into a macro expansion or included declaration body.

## Risks
Anchor selection is heuristic and depends on declaration order in the AST. Comments are included only when `RawComment` begins before the declaration, so unusual comments may still be separated from declarations. Access-section fallback only reasons about explicit `AccessSpecDecl`s and default class/struct access at the end.

## Test/build signals
This file is compiled into clangd refactoring support. Relevant validation should cover anchor ordering, access specifier insertion, Objective-C `@end` insertion, comments attached to declarations, templates, and rejection when insertion location and context declaration are in different files.
