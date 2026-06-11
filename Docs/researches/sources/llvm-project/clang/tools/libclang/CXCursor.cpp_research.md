# Research: sources/llvm-project/clang/tools/libclang/CXCursor.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CXCursor.cpp`
- Purpose: implements the encoding/decoding of `CXCursor` and many cursor-based libclang APIs.
- Important symbols: `MakeCXCursor*` overloads for attrs/decls/stmts/references/macros/includes, `getCursor*` unpackers, `getOverriddenCursors`, selector-identifier helpers, `getTypeRefCursor`, template-argument APIs, cursor-set APIs, `clang_getCursorCompletionString`, dynamic-call/receiver-type queries.
- Dependencies: extensive Clang AST coverage across declarations, statements, Objective-C/C++, templates, preprocessing entities, `ASTUnit`, `CodeCompletionResult`, `CXType`.
- Integration role: this is the core representation layer for libclang cursors; nearly every higher-level API depends on these constructors/unpackers to preserve semantic identity in the C ABI.
- Risks: heavy use of raw `void*` payload slots and cursor-kind-specific invariants; subtle encoding like selector index in `xdata` and “first in decl group” flag in `data[1]` can be easy to break; statement-to-cursor mapping is large and must track AST evolution.
- Study notes: start with `MakeCXCursor(const Decl*)`, `MakeCXCursor(const Stmt*)`, and `getCursorDecl/Expr/Stmt`; many other files assume these encodings exactly.
