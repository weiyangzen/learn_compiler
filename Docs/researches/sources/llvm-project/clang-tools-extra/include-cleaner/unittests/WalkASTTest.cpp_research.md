# Research: sources/llvm-project/clang-tools-extra/include-cleaner/unittests/WalkASTTest.cpp

## Purpose
This file is the primary behavioral test suite for include-cleaner's AST reference walker. It checks which declarations are reported as used and whether references are explicit, implicit, or ambiguous.

## Important APIs/data structures
The central helper is `testWalk(TargetCode, ReferencingCode)`. It builds a `TestAST` with `target.h` force-included, calls `walkAST()` on main-file top-level declarations, and compares reported `NamedDecl` locations and `RefType` values against LLVM annotation points. It also returns `Decl::Kind` values so template tests can assert which declaration form was selected.

## Control flow
`testWalk()` filters callbacks to a single annotated reference location, groups target offsets by `RefType`, emits diagnostic-style notes on mismatches, and returns encountered declaration kinds. The test cases cover ordinary declarations, tag types, class/variable/function templates, using declarations, aliases, namespaces, template names, nested inherited types, member expressions, constructors, operators, variable/function redeclarations, enums, initializer lists, concepts, friend declarations, placement new/delete, and cleanup attributes.

## Dependencies
The file depends on include-cleaner `AnalysisInternal.h` and `Types.h`, Clang AST/source/diagnostic APIs, `TestAST`, LLVM annotations and diagnostics, and gtest/gmock.

## Integration points
`walkAST()` produces `SymbolReference`-like semantic references used by higher-level `walkUsed()` and `analyze()` logic. This file anchors the contract for how AST constructs are mapped to declarations and reference kinds before header providers are considered.

## Risks
The suite documents several Clang AST/source-location edge cases with FIXME comments, especially template instantiation locations and specialization attribution. Changes in Clang AST traversal, canonical declaration selection, or template specialization modeling can alter expected `Decl::Kind` or `RefType` results.

## Test/build signals
Passing tests indicate that include-cleaner recognizes a broad set of C++ reference forms, respects alias and using sugar where intended, marks unresolved overloads and implicit operator/new/delete references appropriately, and avoids traversing irrelevant statements/types during declaration collection.
