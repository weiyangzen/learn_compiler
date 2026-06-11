# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CallLowering.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CallLowering.h`
- Purpose: target-extensible framework for lowering formal args, returns, and calls in GlobalISel.
- Important symbols: `ArgInfo`/`BaseArgInfo` describe split arguments and source IR metadata; `CallLoweringInfo` aggregates a callsite’s ABI state including tail-call flags, sret demotion, swifterror, convergence, ptrauth, and CFI; `ValueAssigner` decides CC locations, while `ValueHandler` materializes register/stack moves; top-level hooks are `lowerFormalArguments`, `lowerReturn`, and `lowerCall`.
- Dependencies/integration: depends on calling-convention lowering (`CCState`, `CCValAssign`), `MachineIRBuilder`, `FunctionLoweringInfo`, `TargetLowering`, `MachinePointerInfo`, IR attributes/types.
- Risks/study notes: the API separates assignment from materialization, which is key to tail-call checks and target overrides; sret/swifterror/ptrauth paths add ABI complexity; split-argument handling and legality of custom CC assignments are core study areas.
