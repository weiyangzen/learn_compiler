# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunction.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunction.h`
- Purpose: the central container for MIR of one LLVM `Function`, owning machine basic blocks plus nearly all function-scoped backend state.
- Important symbols: `MachineFunctionInfo` target-extension base; `MachineFunctionProperties` bitset of pipeline invariants (`IsSSA`, `TracksLiveness`, `NoVRegs`, `Selected`, etc.); EH structs `SEHHandler` and `LandingPadInfo`; nested debugging helpers `VariableDbgInfo`, `Delegate`, `ArgRegPair`, `CallSiteInfo`, `CalledGlobalInfo`, `DebugSubstitution`, `DebugPHIRegallocPos`; major owned subsystems include `MachineRegisterInfo`, `MachineFrameInfo`, `MachineConstantPool`, jump tables, landing pads, frame instructions, call-site metadata, block numbering, allocators/recyclers, and CFG block list.
- Dependencies/integration: depends on LLVM IR, MC, target info, allocators/recyclers, debug metadata, EH personalities, and many codegen classes. It is the integration hub that passes mutate and analyses inspect.
- Risks: this class carries many invariants at once: block numbering vs analysis numbering, property bits vs actual MIR state, delegate/observer callbacks during instruction mutations, and extra side maps keyed by `MachineInstr*` that must be updated when calls are copied/moved/erased. Many APIs assume instruction/block parentage is already established.
- Study notes: read this class as “MIR ownership and side tables.” The most important concepts are property tracking, lifetime ownership via bump allocators/recyclers, call/debug/EH side metadata, and the distinction between structural CFG operations and analysis numbering.
