# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/ExprSequence.h

## Purpose
Declares helpers for reasoning about AST expression evaluation order relative to CFG blocks.

## Important APIs/Data Structures
Defines `ExprSequence` with constructor, `inSequence`, and `potentiallyAfter`. Defines `StmtToBlockMap` with constructor and `blockContainingStmt`. Data members include `ASTContext *`, root statement, synthetic statement mapping, and statement-to-CFG-block mapping.

## Control Flow
The header documents the intended sequencing model: parent statements are treated as sequenced after children, and selected sibling relationships are encoded in implementation. It exposes `potentiallyAfter` as the inverse of a known sequencing relation.

## Dependencies
Includes Clang CFG and lexer headers, LLVM dense maps/sets/vectors, and `../ClangTidy.h`.

## Integration Points
Part of `clangTidyUtils`; checks can combine CFG traversal with `ExprSequence` to decide whether one expression may be evaluated after another.

## Risks
The documented model is a simplification of C++ sequencing rules. Consumers must treat positive "potentially after" results as conservative, not a precise execution trace.

## Test/Build Signals
Compilation validates declarations. Tests are expected through sequencing-sensitive clang-tidy checks.
