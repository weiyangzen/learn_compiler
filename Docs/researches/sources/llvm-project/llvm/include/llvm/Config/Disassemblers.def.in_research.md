# Research: sources/llvm-project/llvm/include/llvm/Config/Disassemblers.def.in

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/Config/Disassemblers.def.in`
Purpose: build-generated template enumerating enabled disassemblers. Important symbols/configuration: requires `LLVM_DISASSEMBLER(TargetName)`, expands `@LLVM_ENUM_DISASSEMBLERS@`, then undefines the macro. Dependencies are configure-time substitution. Integration role: target capability registration for disassembly support. Risks/study notes: comments still mention “assembly parsers”, so the file is partly copy-adapted boilerplate; the actual authoritative content is the generated target list, not the prose.
