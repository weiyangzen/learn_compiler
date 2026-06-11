# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeView.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/CodeView.h`
Purpose: master CodeView constants/types header.

Key symbols/config: enums for type/symbol record kinds, CPU/language/calling convention/class/member/pointer/procedure/register metadata, debug subsection kinds, frame/jump/checksum structures, and helper APIs like `decodeFramePtrReg`, `encodeFramePtrReg`, `alignOf`. Dependencies/integration: shared ABI vocabulary across all CodeView readers, writers, visitors, and stream builders. Risks/study notes: multiple enums duplicate official CV names and LLVM-friendly aliases; `.def` includes are the source of truth for large record/register sets.
