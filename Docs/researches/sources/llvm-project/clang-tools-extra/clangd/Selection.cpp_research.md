# Research: sources/llvm-project/clang-tools-extra/clangd/Selection.cpp

## Purpose
`Selection.cpp` builds `SelectionTree`, clangd's AST-backed representation of what source code is covered by a cursor or range selection. It maps main-file byte ranges through tokens, macro expansions, and AST nodes so features can find the most relevant selected node and its selected ancestors/descendants.

## Important APIs/Data Structures
The public implementations are `SelectionTree::createEach()`, `SelectionTree::createRight()`, the private `SelectionTree` constructor, `SelectionTree::print()`, `SelectionTree::Node::kind()`, `SelectionTree::commonAncestor()`, `SelectionTree::Node::getDeclContext()`, `ignoreImplicit()`, and `outerImplicit()`.

Internal structures do most of the work. `IntervalSet` tracks unclaimed expanded-token ranges so children own syntax before parents. `SelectionTester` maps selected spelled tokens to selectedness and tests expanded-token ranges, including macro arguments, macro bodies, and include locations. `SelectionVisitor` is a `RecursiveASTVisitor` that traverses selected AST nodes, claims tokens, and prunes unrelated subtrees.

## Control Flow
For point selections, `pointBounds()` finds touching spelled tokens and returns right-token then left-token interpretations; `createEach()` tries each interpretation until the caller accepts one, while `createRight()` accepts the first. For non-empty ranges, a single tree is built.

Tree construction creates a root `TranslationUnitDecl`, visits AST nodes, and maintains a parent stack. On push, a node can claim early source ranges such as variable names or destructor names. On pop, children have already claimed their syntax, so the node claims remaining tokens in its source range and is retained only if it is selected or has selected children. Selectedness is aggregated as `Unselected`, `Partial`, or `Complete`; an internal `NoTokens` sentinel resolves nodes with no owned syntax.

Special traversal and claiming logic handles implicit statements, anonymous fields, overloaded operator references, qualified type locations, range-for declarations, opaque values, pseudo-object expressions, concepts, user-defined literals, constructor expressions, `ExprWithCleanups`, `offsetof`, and inside-out declarator type locations.

## Dependencies
The file depends on `Selection.h`, clangd `AST.h`, logging and tracing support, Clang AST node classes, `RecursiveASTVisitor`, `TypeLoc`, `SourceManager`, lexer/token kinds, syntax token buffers, and LLVM bit vectors, STL helpers, casting, string utilities, and raw streams.

## Integration Points
`XRefs.cpp`, semantic selection, hover/navigation/refactoring tweaks, AST dumping, and feature modules use `SelectionTree::commonAncestor()` and node traversal to identify targets. `ParsedAST` token-buffer construction affects this file's performance and correctness. Trace metrics record whether recovery AST nodes were involved in successful selections.

## Risks
Source-location handling is the central risk. Macros, macro arguments expanded multiple times, includes, implicit code, recovery AST, and Clang nodes with inaccurate source ranges can all change which node owns a token. The tree intentionally ignores comments, semicolons, and some qualifiers, which is correct for many features but can surprise callers expecting raw textual coverage.

`commonAncestor()` returns `nullptr` when only the translation unit is common, to avoid callers traversing preamble-heavy TU state. Callers must handle that case. Token ownership depends on traversal order and special cases for declarators and overlapping sibling ranges, so new Clang AST node kinds may need explicit handling.

## Test/Build Signals
Selection behavior is covered indirectly by xref/refactoring tests and directly by selection-tree or show-selection-tree tests. Important cases include cursor ambiguity, empty and non-empty ranges, macros, macro arguments, includes, implicit casts, constructor/destructor references, anonymous fields, `auto`/qualified types, function pointer declarators, range-for loops, user-defined literals, recovery expressions, and selections that touch only ignored tokens. Build failures usually follow Clang AST visitor or token-buffer API changes.
