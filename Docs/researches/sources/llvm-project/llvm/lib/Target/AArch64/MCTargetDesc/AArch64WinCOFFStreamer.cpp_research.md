# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64WinCOFFStreamer.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64WinCOFFStreamer.cpp`
- **Purpose / symbols:** Implements the concrete WinCOFF streamer and the ARM64 Windows unwind-directive emitters. The streamer delegates unwind serialization to `Win64EH::ARM64UnwindEmitter`, while `AArch64TargetWinCOFFStreamer` records a wide range of unwind opcodes into current frame/epilog state.
- **Dependencies / integration:** Built on `MCWinCOFFStreamer`, `MCWin64EH`, and the virtual interface declared in `AArch64TargetStreamer.h`. It is the path by which `.seh_*`-style ARM64 Windows directives become `.xdata` unwind info.
- **Risks / study notes:** Many methods trust operand ranges via asserts; malformed inputs can fail late in debug builds. Prolog/epilog state management is subtle, especially around `emitARM64WinCFIPrologEnd`, `emitARM64WinCFIEpilogStart`, and `emitARM64WinCFIEpilogEnd`.
