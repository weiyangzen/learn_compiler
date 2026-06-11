# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMWinCOFFStreamer.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMWinCOFFStreamer.cpp`
- Purpose: ARM-specific WinCOFF streamer and target streamer, mainly for Windows unwind-info production and Thumb-function marking.
- Main classes: `ARMWinCOFFStreamer : MCWinCOFFStreamer` owns a `Win64EH::ARMUnwindEmitter`; `ARMTargetWinCOFFStreamer : ARMTargetStreamer` translates ARM Windows CFI directives into `WinEH::Instruction` records.
- Important methods: `emitWinEHHandlerData`, `emitWindowsUnwindTables`, `finishImpl`, and a family of `emitARMWinCFI*` methods for alloc/save/epilog/prolog/custom unwind opcodes.
- Dependencies: generic WinCOFF streamer infrastructure, `MCWin64EH` unwind encoding support, assembler state, and ARM target-streamer interface from `ARMMCTargetDesc.h`.
- Integration role: ties ARM assembly directives for Windows EH into `.xdata`/`.pdata` emission, and ensures Thumb functions are flagged in the assembler for relocation/codegen correctness.
- Notable logic: `emitARMWinUnwindCode` appends unwind ops either to the prolog or current epilog; save-mask emission compresses contiguous register ranges into compact unwind opcodes when possible; epilog ending can fold trailing NOP into specialized end opcodes.
- Risks: unwind encoding is stateful and sequencing-sensitive. Prolog/epilog boundaries, frame presence, and mask shape assumptions must match Windows ARM unwind ABI exactly. The code uses many asserts for mask legality.
- Study notes: if investigating `.seh_`-style ARM directives or WinEH emission, start here. The target streamer methods form the semantic bridge between parsed directives and low-level unwind tables.
