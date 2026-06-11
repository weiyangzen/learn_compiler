# Research: sources/llvm-project/llvm/include/llvm/Support/LSP/Protocol.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/LSP/Protocol.h`
Purpose: large data-model header for Language Server Protocol and JSON-RPC types used by LLVM LSP servers. Important symbols: `LSPError`, `URIForFile`, many request/notification parameter structs, text/range/location primitives, diagnostics, completions, code actions, inlay hints, signature help, and the corresponding `toJSON`/`fromJSON` declarations. Dependencies: `JSON.h`, `LogicalResult.h`, `SourceMgr.h`, `raw_ostream`, STL types, and `Compiler.h`. Integration role: canonical schema boundary between transport JSON and typed C++ server logic; `SourceMgr` conversion helpers tie editor coordinates to LLVM source locations. Risks/study notes: this header intentionally mirrors external protocol naming rather than LLVM style; many semantics are subtle, e.g. zero-based positions, optional ranges, deprecated `rootPath` vs `rootUri`, and completion/documentation capability negotiation; most parsing/serialization is declared, not visible here, so correctness depends heavily on paired `.cpp`.
