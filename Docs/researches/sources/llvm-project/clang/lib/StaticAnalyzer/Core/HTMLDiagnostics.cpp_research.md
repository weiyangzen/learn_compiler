# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/HTMLDiagnostics.cpp

Source group: `group-005003-62a91300f088`
Grouped report: `Docs/researches/groups/group-005003-62a91300f088_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/HTMLDiagnostics.cpp`
- Purpose: emits path diagnostics as annotated HTML reports, including multi-file stitching, path bubbles, popup notes, coverage filtering, and SVG control-flow arrows.
- Important symbols/config:
  - `HTMLDiagnostics` derives from `PathDiagnosticConsumer`; constructor captures `PathDiagnosticConsumerOptions`, output directory, `Preprocessor`, and cross-file support flag.
  - Factory helpers: `createHTMLDiagnosticConsumer`, `createHTMLSingleFileDiagnosticConsumer`, `createPlistHTMLDiagnosticConsumer`, `createSarifHTMLDiagnosticConsumer`.
  - Core pipeline: `FlushDiagnosticsImpl` -> `ReportDiag` -> `GenerateHTML` -> `RewriteFile`/`FinalizeHTML`.
  - UI generators: `showHelpJavascript`, `generateKeyboardNavigationJavascript`, `generateArrowDrawingJavascript`, `showRelevantLinesJavascript`.
  - `ArrowMap` tracks control-flow arrow counts between path events.
- Dependencies:
  - Diagnostic model: `PathDiagnostic`, `PathDiagnosticPiece` subclasses, `FilesMade`.
  - Source rewriting/highlighting: `Rewriter`, `HTMLRewrite`, lexer/preprocessor, rewrite buffers.
  - Filesystem and sandbox bypass: `llvm::sys::fs`, `llvm::sys::sandbox::scopedDisable`.
  - Companion emitters: plist and SARIF creation helpers.
- Integration role:
  - This is the analyzer’s rich human-facing report generator, layered alongside minimal text/plist/SARIF consumers.
  - It rewrites source buffers with event markup and metadata comments used by downstream tooling or stable naming conventions.
- Risks:
  - Direct string-built HTML/JS is easy to break and mixes rendering, navigation, and path semantics in one file.
  - `ReportDiag` bypasses LLVM IO sandboxing to write files; that is explicitly marked FIXME and security-relevant.
  - Cross-file report assembly depends on path file-order and rewrite-buffer concatenation; subtle ordering bugs would distort anchors/navigation.
  - Path indexing is nontrivial: arrows, notes, and popup pieces are excluded/reindexed differently, so off-by-one errors are plausible.
- Study notes:
  - `RewriteFile()` is the central path-to-markup pass: it classifies pieces, numbers them, injects popup ranges, then adds line numbers, arrows, syntax highlighting.
  - `FinalizeHTML()` adds summary metadata comments such as bug hash, file, function, line, and path length; these matter for report consumers and dedup workflows.
  - Multi-file support works by rewriting each distinct `FileID`, prefixing anchors/headers, then appending later rewritten buffers into the main file.
