# Research: sources/llvm-project/llvm/include/llvm/CodeGen/CodeGenTargetMachineImpl.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/CodeGenTargetMachineImpl.h`
- Purpose: shared `TargetMachine` implementation for targets using LLVM’s generic CodeGen pipeline.
- Important symbols: `CodeGenTargetMachineImpl`, protected constructor, `initAsmInfo`, overridable `reset`, overrides for `getTargetTransformInfo`, `createPassConfig`, `addPassesToEmitFile`, `addPassesToEmitMC`, `addAsmPrinter`, `createMCStreamer`, plus helper `getEffectiveCodeModel`.
- Dependencies: `TargetMachine`, pass manager, MC streaming, and compiler support.
- Integration role: base class that connects target frontends to target-independent codegen/asm-emission plumbing.
- Risks: `getEffectiveCodeModel` fatally rejects `Tiny` and `Kernel` unless a target overrides policy, so targets needing those models must not rely on the helper unchanged.
- Study notes: this file is the main handoff point between target description and generic codegen pipeline construction.
