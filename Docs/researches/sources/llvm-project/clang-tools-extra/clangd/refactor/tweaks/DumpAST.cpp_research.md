# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/DumpAST.cpp

## Purpose
Defines hidden informational tweaks for debugging AST, selection tree, symbols, and record layouts.

## Important APIs/data structures
- `DumpAST` stores a dumpable `DynTypedNode` and returns its AST dump.
- `ShowSelectionTree` returns `SelectionTree` text.
- `DumpSymbol` prints symbol info under the cursor.
- `DumpRecordLayout` stores a `RecordDecl` and emits ASTContext record layout.

## Control flow
Each tweak implements cheap prepare logic. `DumpAST` walks up selected ancestors until it finds a dumpable decl/stmt/type. `ShowSelectionTree` and `DumpSymbol` are always available. `DumpRecordLayout` requires a selected complete, non-dependent record definition. All apply paths return `Effect::showMessage` rather than edits.

## Dependencies
Depends on clangd xref/symbol helpers, `Tweak.h`, Clang AST type traits/types, ASTContext layout dumping, and LLVM raw string streams.

## Integration points
These hidden tweaks are developer/debug actions available through the normal tweak registry. They are useful for validating selection behavior and semantic symbol resolution used by other refactorings.

## Risks
Output is diagnostic and may be large or editor-dependent. `DumpAST` relies on node kinds with working `DynTypedNode::dump`; unsupported nodes are skipped. `DumpRecordLayout` is hidden because triggering and UI presentation are not polished.

## Test/build signals
Tests should verify hidden registration, message effects, selected-node fallback, symbol dumping at cursor positions, and record-layout gating for incomplete/dependent records.
