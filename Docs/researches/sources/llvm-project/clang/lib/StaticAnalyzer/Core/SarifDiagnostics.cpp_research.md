# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/SarifDiagnostics.cpp

Source group: `group-005005-f0fa97b71396`
Grouped report: `Docs/researches/groups/group-005005-f0fa97b71396_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/SarifDiagnostics.cpp`
- Purpose: implements a SARIF `PathDiagnosticConsumer` for static analyzer reports and also registers a minimal text consumer alongside it.
- Important symbols/configuration: `SarifDiagnostics` stores output path, `LangOptions`, `SourceManager`, and a `SarifDocumentWriter`. `createSarifDiagnosticConsumer()` adds both SARIF and text-minimal consumers; `createSarifDiagnosticConsumerImpl()` adds SARIF only. `createRuleMapping()` derives SARIF rules from checker metadata in `Checkers.inc`. `createResult()` assembles rule id, message, location, issue hash (`clang/issueHash/v1`), optional hosted HTML report URI, and thread flows.
- Dependencies/integration: depends on `PathDiagnostic`, SARIF support classes, checker registry macros, source/lexer utilities, issue hashing, and optional HTML diagnostics output naming. It is an output-format adapter on top of analyzer path diagnostics.
- Risks: output is silently skipped when `Output` is empty; file creation failure only emits a warning. The file is always overwritten, not appended. Thread-flow importance is coarse and many piece kinds default to `Unimportant`. All results are emitted at warning level.
- Study notes: the most relevant logic is path flattening and source-range normalization via `convertTokenRangeToCharRange()`. The HTML cross-linking behavior depends on `FilesMade` entries and `HTML_DIAGNOSTICS_NAME`.
