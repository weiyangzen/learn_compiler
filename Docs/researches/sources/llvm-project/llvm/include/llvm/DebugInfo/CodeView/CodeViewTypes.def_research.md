# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewTypes.def

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeViewTypes.def`
Purpose: X-macro source for CodeView type and member record IDs.

Key symbols/config: separates `TYPE_RECORD`, `TYPE_RECORD_ALIAS`, `MEMBER_RECORD`, and alias variants; covers modern typed records, legacy 16-bit/st records, ID records, numeric leaves, and padding codes. Dependencies/integration: used by `CodeView.h` and typed record machinery for enum generation and dispatch. Risks/study notes: field-list member records are not generally length-prefixed; this distinction is encoded here and matters for parsers like `CVTypeVisitor`.
