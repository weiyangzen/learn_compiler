# Research: sources/llvm-project/llvm/lib/Target/DirectX/DirectX.td

Source group: `group-006500-519a0f17120d`
Grouped report: `Docs/researches/groups/group-006500-519a0f17120d_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DirectX.td`
Purpose: TableGen target description for the DirectX target. Important symbols/configuration: includes `Target.td` and `DXILStubs.td`, remaps pseudo pointer operands with `RemapAllTargetPseudoPointerOperands<DXILClass>`, defines `DirectXInstrInfo`, generic processor model, asm parser/writer stubs, and target `DirectX`. Dependencies: LLVM target TableGen infrastructure, generated stub definitions. Integration role: source for generated register/instruction/subtarget descriptors used across MC/codegen. Risks/study notes: intentionally minimal target model; most real work happens in IR/bitcode pipeline rather than instruction selection.
