# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiTargetMachine.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiTargetMachine.cpp`
Purpose: target machine registration and pass pipeline definition. Important symbols: `LLVMInitializeLanaiTarget`, `getEffectiveRelocModel`, `LanaiTargetMachine` constructor, `createMachineFunctionInfo`, and nested `LanaiPassConfig` with `addIRPasses`, `addInstSelector`, `addPreSched2`, `addPreEmitPass`. Dependencies/integration: registers asm printer, DAG isel, mem/ALU combiner; installs atomic expansion before normal IR passes and delay-slot filler before emit. Risks/study notes: verifier cleanliness is later marked false in the header, implying known verifier gaps; relocation defaults to PIC and code model defaults to Medium, which influences address lowering.
