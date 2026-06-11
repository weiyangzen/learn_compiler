# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFFrameLowering.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFFrameLowering.cpp`
Purpose: provides minimal BPF frame-lowering behavior.
Important symbols/configuration: `hasFPImpl()` always true; empty `emitPrologue`/`emitEpilogue`; `determineCalleeSaves()` clears saves for `R6`-`R9`.
Dependencies: `BPFSubtarget`, machine-frame APIs.
Integration role: reflects BPF’s simple calling convention/frame model in machine codegen.
Risks: intentionally minimal; any future stack/frame complexity must extend this carefully because dynamic stack behavior is largely unsupported elsewhere.
Study notes: notable mostly for what it does not do.
