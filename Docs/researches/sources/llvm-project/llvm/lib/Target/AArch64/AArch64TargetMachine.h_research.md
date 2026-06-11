# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetMachine.h

Source group: `group-006421-775c1d6b664c`
Grouped report: `Docs/researches/groups/group-006421-775c1d6b664c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetMachine.h`
Purpose: declares the AArch64 `TargetMachine` layer that connects LLVM’s generic codegen pipeline to AArch64-specific subtargets, schedulers, object lowering, and machine-function metadata.

Important symbols/configuration:
- `AArch64TargetMachine : CodeGenTargetMachineImpl` is the main entry point.
- `TLOF` stores the target-specific `TargetLoweringObjectFile`.
- `SubtargetMap` caches per-function `AArch64Subtarget` instances; the deleted zero-arg `getSubtargetImpl()` makes the “no default subtarget” rule explicit.
- Pipeline hooks: `createPassConfig`, `registerPassBuilderCallbacks`, `createMachineScheduler`, `createPostMachineScheduler`, `getTargetTransformInfo`.
- MIR/YAML hooks: `createMachineFunctionInfo`, `createDefaultFuncInfoYAML`, `convertFuncInfoToYAML`, `parseMachineFunctionInfo`.
- GlobalISel controls: `getEnableGlobalISelAtO()` and `isGlobalISelOptNone()`.
- Endianness is carried by `isLittle`, with concrete wrappers `AArch64leTargetMachine` and `AArch64beTargetMachine`.

Dependencies:
- Pulls in `AArch64InstrInfo.h`, `AArch64Subtarget.h`, and generic LLVM codegen/data-layout headers.
- Interfaces with `Function`, `MachineFunction`, schedulers, pass manager, YAML MIR parsing, and object file lowering.

Integration role:
- Central coordinator for AArch64 backend behavior across optimization, subtarget selection, instruction scheduling, MIR serialization, and object emission.
- The endian-specific subclasses are the concrete targets exposed to the rest of LLVM target registration.

Risks:
- Per-function subtarget behavior means attribute mismatches or cache-key mistakes would affect correctness broadly.
- `isNoopAddrSpaceCast` only compares pointer sizes; any target-specific semantic difference between address spaces is intentionally ignored here.
- GlobalISel state is subtle because it mixes opt level, CLI enablement, and `optnone` fallback behavior.

Study notes:
- Read this together with the `.cpp` implementation of constructor/reset/subtarget keying to understand how function attributes drive backend behavior.
- The deleted default subtarget accessor is a strong design signal: AArch64 backend decisions are expected to be function-sensitive, not module-global.
