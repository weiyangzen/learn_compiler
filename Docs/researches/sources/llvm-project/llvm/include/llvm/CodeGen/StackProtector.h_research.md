# Research: sources/llvm-project/llvm/include/llvm/CodeGen/StackProtector.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/StackProtector.h`
- Purpose: stack protector analysis and transformation interfaces across new and legacy pass managers.
- Important symbols: `SSPLayoutInfo` stores per-`AllocaInst` `MachineFrameInfo::SSPLayoutKind`, buffer-size threshold, and booleans for required protection/prologue/IR-check emission. `SSPLayoutAnalysis` computes this. `StackProtectorPass` is the new PM pass, and `StackProtector` is the legacy `FunctionPass`.
- Dependencies: IR CFG/instructions, `MachineFrameInfo`, target machine/lowering, pass manager, dominator-tree updating, and target triple support.
- Integration role: decides whether a function needs protection, how protected allocas should be laid out, whether checks are emitted in IR or deferred to SelectionDAG, and copies layout info into `MachineFrameInfo` for later backend stages.
- Risks: split responsibility between IR emission and SelectionDAG emission (`shouldEmitSDCheck`) makes pipeline ordering and target policy significant. Wrong layout classification can undermine stack-canary coverage or placement.
- Study note: `requiresStackProtector` is the main high-level policy hook; `SSPLayoutInfo` is the data handoff object to later codegen.
