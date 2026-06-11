# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/loongarch.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/loongarch.h`
- Purpose: shared LoongArch relocations, inline GOT/PLT helpers, and relaxation-related edge definitions. Important symbols are `EdgeKind_loongarch`, pointer/stub creators, `GOTTableManager`, and `PLTTableManager`.
- Dependencies / integration: models both 32-bit and 64-bit pointer cases, page-relative relocations, multi-instruction call forms, and additive/subtractive data relocations including ULEB128 forms; builders rewrite request edges into concrete ones and synthesize GOT/stub sections. Risks and study notes: semantics depend on `LinkGraph::getPointerSize()`, relaxation uses explicit `AlignRelaxable` markers, and several relocation comments describe paired-instruction behavior that callers must preserve.
