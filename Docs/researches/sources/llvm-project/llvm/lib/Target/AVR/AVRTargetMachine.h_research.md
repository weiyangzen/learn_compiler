# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRTargetMachine.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetMachine.h`
Purpose: declares AVR’s `CodeGenTargetMachineImpl` subclass and its target-specific overrides.
Important symbols/configuration: `getObjFileLowering()`, `createPassConfig()`, `createMachineFunctionInfo()`, `getTargetTransformInfo()`, `isNoopAddrSpaceCast()`.
Dependencies: `AVRFrameLowering`, `AVRISelLowering`, `AVRInstrInfo`, `AVRSelectionDAGInfo`, `AVRSubtarget`.
Integration role: exposes the backend services other LLVM layers query during codegen.
Risks: `isNoopAddrSpaceCast()` relies only on pointer-size equality; correctness depends on later re-casting before dereference, as noted in comment.
Study notes: the class stores `TLOF` and a single `SubTarget`; useful when tracing where target queries resolve.
