# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewSymbols.def

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewSymbols.def`
Purpose: X-macro list of CodeView symbol record IDs plus typed-record aliases.

Key symbols/config: macros `CV_SYMBOL`, `SYMBOL_RECORD`, `SYMBOL_RECORD_ALIAS`; enumerates legacy and modern symbol kinds, including aliased typed records like `ProcSym`, `LocalSym`, `DataSym`, `ScopeEndSym`. Dependencies/integration: feeds both raw `SymbolKind` enums and visitor/mapper typed dispatch tables. Risks/study notes: many records are historical; the alias macros show which kinds LLVM treats as structurally identical.
