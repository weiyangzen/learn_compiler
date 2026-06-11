# Research: sources/llvm-project/clang/lib/Tooling/Syntax/BuildTree.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Syntax/BuildTree.cpp`
- Purpose: builds Clang’s concrete-ish syntax tree from AST nodes plus a token buffer, preserving token coverage, child roles, and modifiability/originality metadata.
- Important symbols: `IgnoreImplicit*` helpers normalize away implicit AST wrappers; `GetStartLoc` and declarator helpers compute syntax ranges; `ASTToSyntaxMapping` maps AST entities to syntax nodes; `syntax::TreeBuilder` manages a forest of pending token-backed subtrees and folds them into larger syntax nodes; `BuildTreeVisitor` is a large post-order `RecursiveASTVisitor` that covers declarations, statements, expressions, type locs, nested-name specifiers, templates, lists, and declarators.
- Dependencies: AST/TypeLoc APIs, `TokenBufferTokenManager`, `syntax::{Nodes,Tokens,Tree}`, `ParentMap`-style lookup through `ASTContext::getParents`, and `NumericLiteralParser` for UDL classification.
- Integration: `syntax::buildSyntaxTree()` constructs `TreeBuilder`, traverses the whole AST, then finalizes a `syntax::TranslationUnit`. This is the core producer for the Syntax library used by later mutation and replacement computation.
- Risks: this code relies heavily on exact token/AST alignment and many assertions. Unsupported constructs fall back to `Unknown*` nodes or `llvm::report_fatal_error`/`llvm_unreachable`; comments note missing coverage and hacks for RAV traversal gaps, decltype/template cases, and nested namespace definitions.
- Study notes: the key design is token-first. Every expanded token starts as a leaf in `Forest`; AST visitation only groups and annotates those leaves. Understanding `foldNode`, `foldList`, role assignment, and the “pending forest” model is more important than memorizing each visitor override.
