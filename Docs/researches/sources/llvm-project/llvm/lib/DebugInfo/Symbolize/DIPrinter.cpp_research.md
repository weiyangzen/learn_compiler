# Research: sources/llvm-project/llvm/lib/DebugInfo/Symbolize/DIPrinter.cpp

Source group: `group-006329-ce646631d2e1`
Grouped report: `Docs/researches/groups/group-006329-ce646631d2e1_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/Symbolize/DIPrinter.cpp`
Purpose: prints `DIContext` results in plain, GNU, LLVM, or JSON forms, optionally including source context. Key pieces are the local `SourceCode` loader/pruner, `PlainPrinterBase` formatting pipeline, and JSON conversion helpers for `DILineInfo`, `DIInliningInfo`, `DIGlobal`, and locals. Integration: this is the output surface for symbolization queries, bridging abstract debug info to user-visible text/JSON. Risks/study: source-context printing may hit the filesystem per record, missing fields normalize to `Addr2LineBadString`, and JSON output includes preformatted source snippets rather than structured line arrays.
