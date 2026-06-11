# Research: sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameAnalyzer.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameAnalyzer.h`
Purpose: receiver implementation that applies `DWARFCFIAnalysis` frame-by-frame over a function stream.

Key symbols/config: derives from `CFIFunctionFrameReceiver`, owns `SmallVector<DWARFCFIAnalysis> UIAs`, and exposes `startFunctionFrame`, `emitInstructionAndDirectives`, `finishFunctionFrame`, plus a destructor with invariant checking. Dependencies/integration: intended consumer of `CFIFunctionFrameStreamer`; errors and warnings flow through `MCContext`. Risks/study notes: stacked analyzer storage suggests nested/interleaved frame support mirroring streamer behavior; destructor assertions enforce balanced frame lifecycle.
