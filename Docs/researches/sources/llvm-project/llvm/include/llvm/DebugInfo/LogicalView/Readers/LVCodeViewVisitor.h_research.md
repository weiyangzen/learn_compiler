# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Readers/LVCodeViewVisitor.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Readers/LVCodeViewVisitor.h`
Purpose: declares the visitor layer that walks CodeView type and symbol records and builds LogicalView elements. Important symbols: `LVTypeVisitor`, `LVSymbolVisitorDelegate`, `LVSymbolVisitor`, and `LVLogicalVisitor`; notable state includes current type/symbol/scope tracking, scope stack management, inlinee metadata, and many `visitKnownRecord` / `visitKnownMember` overloads for CodeView record kinds. Dependencies/integration: depends heavily on `codeview::*` visitor/deserializer APIs and is the core translation engine used by `LVCodeViewReader`. Risks/study notes: the mapping is stateful and context-sensitive (`HasIds`, compile-unit scope tracking, frame-register heuristics for parameter vs local classification); many bugs here would show up as malformed hierarchy or wrong type/symbol attachment rather than parse failures.
