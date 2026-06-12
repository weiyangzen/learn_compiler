# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseScopedLockCheck.cpp

## Purpose
Implements `modernize-use-scoped-lock`, suggesting `std::scoped_lock` instead of `std::lock_guard`, including multiple-lock groups.

## Important APIs/Data Structures
Uses `VarDecl`, `DeclStmt`, `CompoundStmt`, `TypeSourceInfo`, `TemplateSpecializationTypeLoc`, and helper functions for recognizing `std::lock_guard` canonical/template types and grouping consecutive declarations.

## Control Flow
Matchers find single lock declarations, blocks with multiple lock declarations, typedefs, type aliases, and using declarations depending on options. `check` dispatches to diagnostics for lock groups or type spelling. Single-lock fixes replace the type with `std::scoped_lock` and reorder `(mutex, std::adopt_lock)` to `(std::adopt_lock, mutex)`. Multiple consecutive locks produce a primary diagnostic plus notes. Typedef/alias/using fixes replace `lock_guard` spelling with `scoped_lock`.

## Dependencies
Depends on AST declarations/statements/types, AST matchers, source locations, lexer source text, and LLVM small vectors/twines.

## Integration Points
Registered as `modernize-use-scoped-lock`. Options are `WarnOnSingleLocks` and `WarnOnUsingAndTypedef`. Enabled for C++17 and source-spelled traversal.

## Risks
Multiple-lock groups are diagnosed but not automatically merged. Fixes assume constructor argument counts of one or two for `lock_guard`. Alias and using handling depends on precise type-source locations.

## Test/Build Signals
Tests should cover single locks, adopt-lock argument order, multiple consecutive lock guards, separated lock groups, typedefs, aliases, using declarations, option toggles, and C++17 gating.
