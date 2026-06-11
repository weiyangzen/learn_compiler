# Research: sources/llvm-project/clang/include/clang/AST/APNumericStorage.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/APNumericStorage.h`
- Purpose: compact storage helper for `APInt` / `APFloat` payloads inside AST nodes without leaking heap allocations that normal APInt/APFloat internals might perform.
- Important symbols: `APNumericStorage`, `APIntStorage`, `APFloatStorage`.
- Design: stores small values inline in `uint64_t VAL`; larger values use `uint64_t *pVal`. `BitWidth` decides which representation is active via `hasAllocation()`.
- Dependencies: LLVM `APInt`, `APFloat`; Clang `ASTContext` allocator via `setIntValue`.
- Integration role: intended for literal-like AST nodes (`IntegerLiteral`, `FloatingLiteral`, `EnumConstantDecl`) that live in `ASTContext` bump allocation and therefore need allocator-aware numeric backing storage.
- Visible risks: copy/assignment are deleted, so these storage wrappers are non-copyable and must be embedded/managed carefully; `setIntValue` is only declared here, so allocator and ownership correctness lives elsewhere.
- Study notes: `APFloatStorage` serializes floats through `bitcastToAPInt()`, so semantics must always be supplied on read via `getValue(const llvm::fltSemantics&)`.
