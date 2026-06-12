# Research: sources/llvm-project/clang-tools-extra/clangd/Selection.h

## Purpose
`Selection.h` declares `SelectionTree`, the public clangd abstraction for resolving cursor/range selections to AST nodes. It lets features reason about ambiguous source selections without each feature reimplementing token, AST, and macro handling.

## Important APIs/Data Structures
`SelectionTree::createEach()` creates one or more possible trees for a source range and invokes a callback until one is accepted. `SelectionTree::createRight()` creates a single tree, preferring the right token for empty ambiguous selections.

`SelectionTree::Selection` classifies each retained node as `Unselected`, `Partial`, or `Complete`. `SelectionTree::Node` stores parent/children links, a `DynTypedNode` pointing into the AST, selectedness, and helpers `getDeclContext()`, `kind()`, `ignoreImplicit()`, and `outerImplicit()`. `commonAncestor()` returns the most specific common ancestor for selected nodes, while `root()` exposes the translation-unit root.

## Control Flow
Callers provide an `ASTContext`, a `syntax::TokenBuffer`, and main-file byte offsets. The implementation constructs a filtered tree containing only selected nodes and their lexical ancestors, not the full AST. Callers usually start at `commonAncestor()`, then walk parents or children looking for a desired AST node kind.

The class is move-only because nodes contain pointers to other nodes. It owns node storage in a `std::deque` for pointer stability and stores `DynTypedNode` values that reference AST objects owned elsewhere.

## Dependencies
The header depends on Clang AST type traits, pretty printing, syntax token buffers, LLVM small vectors, and the standard stack container. It exposes `DynTypedNode`, `DeclContext`, `PrintingPolicy`, and token-buffer concepts in its API.

## Integration Points
Selection is a common input to navigation, hover, semantic selection ranges, code tweaks, refactorings, AST dumping, and find-target logic. Features that need the selected declaration, expression, type, namespace specifier, constructor initializer, attribute, concept reference, or other traversed AST entity use this tree rather than raw source offsets.

## Risks
The API only models AST-backed constructs and explicitly omits comments, directives, whitespace, and semicolons. It is main-file oriented, even though macros and includes are handled pragmatically. `commonAncestor()` may be `nullptr` when the translation unit would be the only answer, and node AST pointers are only valid while the source AST remains alive.

Because empty selections may have multiple plausible interpretations, callers using only `createRight()` may miss cases where the left token is the intended target. Callers that inspect implicit wrappers should use `ignoreImplicit()` and `outerImplicit()` deliberately.

## Test/Build Signals
Header-level build signals include API drift in `DynTypedNode`, `syntax::TokenBuffer`, or AST node ownership. Tests should exercise move-only behavior, ambiguous point selections through `createEach()`, `commonAncestor()` null handling, implicit wrapper helpers, declaration-context lookup, printable node kinds, and feature-level behavior for selected expressions/types/declarations.
