# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/DumpASTTests.cpp

## Purpose
This file tests clangd's `dumpAST()` support for rendering selected Clang AST nodes into clangd's `ASTNode` tree format. It verifies user-facing dump content, source ranges, arcana text, handling of nodes without main-file ranges, recovery from broken syntax, and nested template constructs.

## Important APIs/Data Structures
- `dumpAST(DynTypedNode, TokenBuffer, ASTContext)`: main API under test.
- `ASTNode`: expected output with `kind`, `detail`, `range`, `arcana`, and `children`.
- `ParsedAST` and `TestTU`: build parseable ASTs from inline snippets.
- `findUnqualifiedDecl()` and `findDecl()`: locate AST declarations to dump.
- `Annotations`: marks expected ranges for variables, type locations, and malformed functions.
- `DynTypedNode`: wraps Clang AST declarations or translation-unit nodes for generic dumping.

## Control Flow
`BasicInfo` builds several small translation units and dumps the declaration named `root`, comparing `llvm::to_string(ASTNode)` against exact multiline expectations. The cases cover functions, namespaces and records, implicit constructors/destructors, templates, overloaded operators, member access, casts, temporaries, type specifiers, and dependent names. `Range` verifies that a variable declaration and its type child receive separate source ranges. `NoRange` dumps the translation unit and checks header declarations are omitted from children while main-file declarations remain. `Arcana` checks raw Clang dump details are attached. `UnbalancedBraces` validates range recovery on incomplete code. `NestedTemplates` ensures the dumper does not crash on `template` nested-name constructs.

## Dependencies
The test includes `Annotations.h`, `DumpAST.h`, `TestTU.h`, Clang `ASTTypeTraits`, LLVM `ScopedPrinter`, and GTest/GMock. It depends on clangd tokenization and AST construction but does not invoke the LSP server or index.

## Integration Points
`dumpAST()` feeds clangd diagnostic/debug tooling and AST-inspection features. These tests define expectations for how Clang AST internals are simplified into clangd node labels and how main-file source ranges are exposed to callers.

## Risks
The exact dump text is sensitive to Clang AST changes such as new implicit declarations, changed cast nodes, or altered destructor/constructor emission. Range recovery around macros, headers, and malformed syntax is fragile because the dumper must map Clang source locations through clangd's token buffer. Tests that compare full textual dumps can fail for legitimate upstream AST representation changes.

## Test/Build Signals
The file contributes `DumpASTTests.*` cases to the clangd unittest binary. Strong signals are exact string comparisons for dump stability, range assertions for editor integration, and no-crash coverage for incomplete syntax and nested templates.
