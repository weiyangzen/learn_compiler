# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SelectionTests.cpp

## Purpose

This file tests clangd's `SelectionTree`, which maps LSP point/range selections onto Clang AST nodes. It verifies common-ancestor selection, partial versus complete selected-node marking, macro expansion handling, pathological preprocessor cases, implicit AST nodes, lexical declaration contexts, Objective-C constructs, C++20 concepts, attributes, and many historical crash regressions.

## Important APIs/Data Structures

- `SelectionTree::createRight` and `SelectionTree::createEach` are the primary APIs under test.
- `SelectionTree::Node` exposes `ASTNode`, `Children`, `Parent`, selected state, `kind()`, `ignoreImplicit()`, `outerImplicit()`, and `getDeclContext()`.
- Helpers `makeSelectionTree`, `nodeRange`, `nodeKind`, `allNodes`, and `verifyCommonAncestor` construct trees and compare selected AST ranges to annotations.
- `Annotations` supplies cursor positions and expected node ranges.
- `TestTU` and `ParsedAST` provide tokens, AST context, diagnostics, language arguments, and additional include files.

## Control Flow

`SelectionTest.CommonAncestor` is a large table of annotated snippets. For each case the test builds an Objective-C++/C++20 AST, creates a selection tree, checks whether a common ancestor exists, compares the node kind and source range, validates that no selected nodes exist above the common ancestor, and checks selection-recovery metrics.

Other tests focus on specific behavior: injected class names choose the real record declaration, pseudo-destructor traversal does not crash, recovery expressions emit metrics, selected nodes are marked complete or partial, preprocessor/include selections map or do not map as intended, macro arguments expanded multiple times select only the intended spelling, implicit AST nodes can be traversed/ignored, and ambiguous selections can enumerate multiple trees.

The final tests check declaration-context reporting for namespace out-of-line definitions and lambdas, and verify that concept references through `using` declarations preserve the `UsingShadow` found declaration.

## Dependencies

The file depends on clangd `Selection.h`, `SourceCode.h`, `TestTU.h`, `support/TestTracer.h`, Clang AST declaration/concept headers, LLVM casting, and gtest/gmock. It relies on Clang source-location and AST range behavior, including macro and token spelling semantics.

## Integration Points

This is a central integration guard between clangd's token buffer, Clang AST traversal, source range conversion, selection recovery metrics, macro expansion mapping, Objective-C AST nodes, and semantic consumers that depend on `SelectionTree`. It also guards behavior needed by higher-level features such as rename, hover, code actions, and semantic selection.

## Risks

- The common-ancestor table encodes many AST modeling details; upstream Clang AST range changes can cause failures even when user-visible behavior is arguably acceptable.
- Macro expansion and include-file behavior is fragile because spelling, expansion, and file locations interact.
- Some expected `nullptr` selections are policy decisions, especially around preprocessor directives, whitespace, semicolons, and translation-unit-wide selections.
- Recovery-expression metrics are part of the assertion surface and can change if parser recovery improves.

## Test/Build Signals

Passing this file signals that clangd can construct stable selection trees across C++, Objective-C++, macros, concepts, attributes, and malformed code. Failures usually indicate AST traversal regressions, range-conversion issues, changed macro spelling semantics, or altered Clang AST node source ranges.
