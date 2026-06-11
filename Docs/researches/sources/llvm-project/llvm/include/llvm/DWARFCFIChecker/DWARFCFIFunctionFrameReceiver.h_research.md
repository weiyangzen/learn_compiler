# Research: sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameReceiver.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWARFCFIChecker/DWARFCFIFunctionFrameReceiver.h`
Purpose: abstract callback interface for consuming DWARF function-frame streams.

Key symbols/config: three overridable hooks: `startFunctionFrame`, `emitInstructionAndDirectives`, `finishFunctionFrame`; stores `MCContext &Context`; copy operations deleted. Dependencies/integration: `DWARFCFIFunctionFrameStreamer` pushes parsed frame boundaries and instruction/directive bundles through this interface. Risks/study notes: default hook implementations are no-ops, so missing overrides silently discard data.
