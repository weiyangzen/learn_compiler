# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/PlistDiagnostics.cpp

Source group: `group-005003-62a91300f088`
Grouped report: `Docs/researches/groups/group-005003-62a91300f088_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/PlistDiagnostics.cpp`
- Purpose: emits analyzer diagnostics as plist, including structured bug paths, control-flow edges, notes, fixits, macro expansions, file tables, coverage, and optional statistics.
- Important symbols/config:
  - `PlistDiagnostics` is a `PathDiagnosticConsumer` with `PathGenerationScheme::Extensive`, logical-op control-flow support, and optional cross-file support.
  - Factories: `createPlistDiagnosticConsumerImpl`, `createPlistDiagnosticConsumer`, `createPlistMultiFileDiagnosticConsumer`.
  - `PlistPrinter` serializes individual path pieces through `ReportPiece` and kind-specific helpers (`ReportEvent`, `ReportCall`, `ReportControlFlow`, `ReportNote`, `ReportPopUp`, `ReportMacroSubPieces`, `ReportMacroExpansions`).
  - `printCoverage()` serializes `ExecutedLines`.
  - Macro expansion lookup is CTU-aware via `getExpandedMacro()`.
- Dependencies:
  - `PathDiagnostic` model, plist support helpers, source manager/lexer, `CrossTranslationUnitContext`, `MacroExpansionContext`, `FilesMade`, and LLVM statistics JSON.
- Integration role:
  - Provides the machine-readable structured report format that other tools and IDE integrations can consume.
  - Coordinates with HTML/text consumers by sharing output registration via `filesMade`.
- Risks:
  - Serialization logic assumes path partitioning where notes precede the rest; assertion failure if producer changes ordering.
  - Some fixit/control-flow combinations are explicitly unimplemented and asserted away.
  - Macro expansion support is conditional and depends on both local and CTU expansion contexts being available.
- Study notes:
  - `FlushDiagnosticsImpl()` first scans all diagnostics to build `FIDMap`/file tables, then serializes the full plist in one pass.
  - `ReportCall()` preserves nesting depth and inserts call-enter/call-exit synthetic events separately from the nested path.
  - The plist includes both stable-ish metadata (`issue_hash_content_of_line_in_context`) and contextual info (`issue_context_kind`, `issue_hash_function_offset`).
