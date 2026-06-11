# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewLanguages.def

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewLanguages.def`
Purpose: X-macro source for CodeView source-language IDs.

Key symbols/config: `CV_LANGUAGE(NAME, ID)` entries including mainstream languages plus LLVM-specific compatibility entries `D` and `OldSwift`; undefines `CV_LANGUAGE` at end. Dependencies/integration: included by `CodeView.h` to populate `SourceLanguage`. Risks/study notes: comments explicitly note mismatches with Microsoft’s official enum coverage.
