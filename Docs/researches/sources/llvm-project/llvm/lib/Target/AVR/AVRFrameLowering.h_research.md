# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRFrameLowering.h

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRFrameLowering.h`
Purpose: declaration of the AVR frame-lowering interface.

Important symbols/configuration: exposes overrides for prologue/epilogue emission, callee-save spill/restore, reserved/simplified call frame logic, callee-save determination, call-frame pseudo elimination, and `hasFPImpl`.

Dependencies/integration: this is the interface paired with `AVRFrameLowering.cpp`, plugged into the AVR target machine’s backend pipeline.

Risks/study notes: all interesting behavior is out-of-line; this header is mainly useful for locating which TargetFrameLowering hooks AVR customizes.
