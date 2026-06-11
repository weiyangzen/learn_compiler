# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTF.def

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTF.def`
Purpose: X-macro list of BTF kind IDs.

Key symbols/config: caller must define `HANDLE_BTF_KIND`; file enumerates kinds `UNKN` through `ENUM64`, then undefines the macro. Dependencies/integration: consumed by `BTF.h` to define `TypeKinds`. Risks/study notes: IDs must track Linux kernel BTF ABI; this file is the canonical local mapping point.
