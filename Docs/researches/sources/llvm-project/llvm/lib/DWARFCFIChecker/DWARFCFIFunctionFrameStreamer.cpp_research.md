# Research: sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIFunctionFrameStreamer.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIFunctionFrameStreamer.cpp`
- Purpose: intercepts streamed machine instructions and CFI frame events, batches directives with the preceding instruction, and forwards them to a `Receiver` implementing frame analysis.
- Important symbols/config: `updateReceiver`, `emitInstruction`, `emitCFIStartProcImpl`, `emitCFIEndProcImpl`; tracks `FrameIndices`, `LastInstructions`, and `LastDirectiveIndices` per nested frame.
- Dependencies/integration: extends `MCStreamer` behavior around DWARF frame info, reading `getDwarfFrameInfos()` and translating assembler-emission timing into analyzer callbacks.
- Risks/study notes: current `startFunctionFrame` call hardcodes `false` for `IsEH` with a TODO, so EH/non-EH distinction is visibly incomplete. The logic assumes directives belong either to prologue or the immediately previous instruction.
