# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRFrameLowering.cpp

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRFrameLowering.cpp`
Purpose: AVR implementation of stack frame setup/teardown, callee-save handling, call-frame pseudo elimination, and a frame-analysis pass.

Important symbols/configuration: `AVRFrameLowering` uses downward-growing stack, byte alignment, and local offset `-2`. `emitPrologue`/`emitEpilogue` handle interrupt/signal-specific save/restore of tmp/zero/SREG, establish `Y` (`R29:R28`) as frame pointer when needed, and use pseudo ops `SPREAD`/`SPWRITE` plus `SBIW/ADIW/SUBIW` for stack adjustment. `hasFPImpl` is driven by spills, allocas, stack args, or variable-sized objects. `AVRFrameAnalyzer` scans `MachineFrameInfo` and frame-index-using instructions to mark `HasAllocas` and `HasStackArgs`.

Dependencies/integration: depends on `AVRMachineFunctionInfo`, `AVRSubtarget`, `AVRInstrInfo`, and pseudo instructions later expanded by `AVRExpandPseudo`. `eliminateCallFramePseudoInstr` rewrites stack setup/destroy around calls and invokes `fixStackStores` to retarget stack-argument stores.

Risks/study notes: correctness depends on tight coordination with pseudo expansion and subtarget-specific SP-write rules. `fixStackStores` comment says “Use Y as the base pointer,” but the code rewrites to `AVR::R31R30`; that mismatch should be checked as either stale comment or bug. Interrupt/SP update handling is architecture-sensitive, especially XMEGA-specific interrupt suppression semantics. The analyzer only checks a limited opcode set when inferring stack-argument usage.
