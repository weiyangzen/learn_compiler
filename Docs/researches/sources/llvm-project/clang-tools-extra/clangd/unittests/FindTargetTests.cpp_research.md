# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FindTargetTests.cpp

## Purpose

This file is a broad unit-test suite for clangd's target-finding logic. It verifies two related behaviors: mapping selected AST nodes to referenced declarations through `allTargetDecls()`, and enumerating explicit source references through `findExplicitReferences()`. The coverage intentionally spans ordinary C++ expressions, declarations, types, templates, dependent constructs, recovery AST nodes, Objective-C constructs, designators, `offsetof`, labels, overloaded operators, and using declarations.

## Important APIs/data structures

- `PrintedDecl` is a test-only representation of a `NamedDecl` plus its `DeclRelationSet`; it pretty-prints the first declaration line and compares both name text and relation flags.
- `TargetDeclTest` owns `Code` and `Flags`, builds a `TestTU`, creates a `SelectionTree`, checks the selected AST node kind, and collects `allTargetDecls()` results through the AST heuristic resolver.
- `EXPECT_DECLS` is the central assertion macro for target-declaration cases. It preserves source line numbers and compares unordered `PrintedDecl` values.
- `FindExplicitReferencesTest` builds C++20 Objective-C++ test TUs, calls `findExplicitReferences()` on top-level declarations, function bodies, namespaces, or Objective-C containers, and rewrites code with `$N^` markers for stable expectations.
- `ReferenceLoc` output is rendered with target sets, declaration markers, and qualifier strings, making the tests sensitive to both source locations and semantic target selection.

## Control flow

The first half uses `TargetDeclTest`: each case writes annotated code with one selected range, builds an AST via `TestTU::withCode()`, creates a right-biased `SelectionTree`, asserts the selected node kind, then calls `allTargetDecls()` on that node. Test groups progressively exercise expression references, recovery AST behavior, using declarations, base specifiers, constructor initializers, designated initializers, `offsetof`, nested-name specifiers, type locs, class/function/variable/type-alias templates, concepts, coroutines, rewritten operators, dependent expressions/types, typedef cascades, recursive templates, and Objective-C syntax.

The second half uses `FindExplicitReferencesTest`: it parses larger snippets, calls `findExplicitReferences()` over selected declaration scopes, sorts references by source order, inserts annotation markers into the original source, and dumps each reference's semantic target information. `AllRefsInFoo` focuses on references inside a function, namespace, or Objective-C container named `foo`; `AllRefs` covers all top-level references for Objective-C interface/category/implementation forms.

## Dependencies

The file directly includes `FindTarget.h`, `Selection.h`, and `TestTU.h`, plus Clang AST declaration headers, `SourceLocation`, LLVM string/casting/raw stream utilities, LLVM annotations, and gtest/gmock. It depends heavily on `TestTU` for isolated AST construction, `SelectionTree` for source-range-to-AST-node mapping, and clangd's heuristic resolver for ambiguous or dependent references.

## Integration points

These tests are an executable specification for clangd features that need reliable "go to definition", references, rename, highlighting, and semantic navigation behavior. `allTargetDecls()` and `findExplicitReferences()` sit close to LSP-facing operations, while `SelectionTree` ties editor cursor/range positions to AST nodes. Objective-C and recovery cases show that the same target-finding layer must serve mixed-language and partially invalid source files.

## Risks

The expected output relies on declaration pretty-printing and AST node kind spelling, so upstream Clang AST formatting or node-shape changes can break tests without changing user-visible behavior. Template and dependent-name tests are fragile because heuristic resolution must balance incomplete information with useful targets. The reference annotation machinery has explicit limitations around macro locations and contains FIXME comments for conversion operators and destructor targeting, indicating known semantic edge cases. Because expectations are large string literals, failures can be noisy and require careful source-order comparison.

## Test/build signals

The file is a gtest suite in the clangd unit-test target. Passing signals include exact AST node kind matches, unordered declaration target matches for `allTargetDecls()`, and exact annotated-code/reference-dump matches for `findExplicitReferences()`. It uses `-std=c++20`, `-xobjective-c++`, `-xc`, and `-Xclang -frecovery-ast` in selected cases, so build configurations must support those parser modes.
