# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/IRTranslator.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/IRTranslator.h`
- Purpose: declares the `IRTranslator` machine-function pass that lowers LLVM IR into generic MIR for GlobalISel.
- Important symbols/configuration: large translation surface (`translate*` methods for loads/stores/calls/intrinsics/branches/switches/atomics/debug info/etc.); `ValueToVRegInfo` maps IR `Value` to flattened vregs/offsets using bump allocators; maintains `MachinePreds`, `PendingPHIs`, `FrameIndices`, `SwiftError`, builders, analysis pointers, `EnableOpts`, `HasTailCall`, and stack protector state.
- Dependencies: central dependency hub across `CallLowering`, `MachineIRBuilder`, `FunctionLoweringInfo`, `SwitchLoweringUtils`, `SwiftErrorValueTracking`, `TargetLowering`, alias/debug/remark infrastructure, and LLVM IR classes.
- Integration role: entry point from IR into the GlobalISel pipeline; produces the generic MIR later consumed by legalization, regbankselect, and instruction selection.
- Risks: very stateful pass with many side maps and deferred fixups (`PendingPHIs`, constant materialization, split CFG bookkeeping). Several stubs still return `false`, so unsupported IR constructs must be handled by caller policy or fallback paths outside this header.
- Study notes: `ValueToVRegInfo` is important because aggregates are flattened to multiple registers/offsets; `MachinePreds` shows that IR-to-MIR CFG translation is not always 1:1, especially around switches and EH.
