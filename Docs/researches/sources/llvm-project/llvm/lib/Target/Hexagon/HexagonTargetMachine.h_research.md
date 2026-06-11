# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetMachine.h

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetMachine.h`
Purpose: declaration of the target-machine class wrapping object-file lowering, the default subtarget, a per-CPU/feature subtarget cache, scheduler construction, TTI exposure, MIR/YAML conversion, and pass-config creation. Important APIs are `getSubtargetImpl`, `registerPassBuilderCallbacks`, `createPassConfig`, `createMachineFunctionInfo`, and `createMachineScheduler`.

Dependencies/integration: derives from `CodeGenTargetMachineImpl`, holds `HexagonSubtarget` and `HexagonTargetObjectFile`, and serves as the top-level entry point for backend setup. Study note: the mutable `SubtargetMap` makes function attributes materially affect codegen configuration.
