# Research: sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameStreamer.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameStreamer.h`
Purpose: specialized `MCStreamer` that segments instruction/CFI output into `.cfi_startproc`/`.cfi_endproc` frames and forwards them to a receiver.

Key symbols/config: overrides `emitInstruction`, `emitCFIStartProcImpl`, `emitCFIEndProcImpl`; uses stack-like vectors `LastInstructions`, `LastDirectiveIndices`, `FrameIndices`; `updateReceiver` flushes pending instruction plus directives. Dependencies/integration: built atop `MCStreamer` internals and a `CFIFunctionFrameReceiver`; assumes nested frame structure matches `MCStreamer` DWARF frame stacks. Risks/study notes: assertions guard misuse outside an active frame; buffering the “last instruction” means ordering is subtle and worth tracing during implementation review.
