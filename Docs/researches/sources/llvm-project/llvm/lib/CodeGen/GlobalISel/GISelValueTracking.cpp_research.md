# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GISelValueTracking.cpp

Source group: `group-006279-618b9a68a397`
Grouped report: `Docs/researches/groups/group-006279-618b9a68a397_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GISelValueTracking.cpp`
- Purpose: main GlobalISel dataflow/value-reasoning engine for integer known bits, alignment, sign bits, shift ranges, and floating-point class inference, with both legacy and new pass-manager entry points.
- Important symbols: `GISelValueTracking` ctor; integer APIs `computeKnownAlignment`, `getKnownBits`, `computeKnownBitsImpl`, `computeNumSignBits`, `getValidShiftAmountRange`; FP APIs `computeKnownFPClass`, `isKnownNeverNaN`; pass wrappers `GISelValueTrackingAnalysisLegacy`, `GISelValueTrackingAnalysis`, `GISelValueTrackingPrinterPass`.
- Dependencies/configuration: extensive dependence on `MachineRegisterInfo`, `TargetLowering` target hooks (`computeKnownBitsForTargetInstr`, `computeKnownFPClassForTargetInstr`, boolean content, denormal mode, free-form target refinements), `KnownBits`, `KnownFPClass`, `ConstantRange`, GlobalISel pattern matchers, IR metadata/range handling, and LLT/DataLayout semantics. Recursion depth is configurable and defaults to `2` at `-O0`, `6` otherwise in the legacy wrapper.
- Integration role: analysis backbone used by combines and legalization to prove facts about generic machine IR before instruction selection; supports both scalar and vector reasoning, including demanded-elements propagation for fixed/scalable vectors.
- Risks/study notes: this file is correctness-critical and highly recursive; many cases bail out conservatively for scalable vectors, invalid LLTs, unknown demanded elements, or max-depth exhaustion; target hooks are the fallback/default for unhandled opcodes, so target behavior materially changes results; FP-class reasoning incorporates fast-math flags and denormal mode, making silent semantic differences possible if flags are mishandled; study the switch structure by category (integer arithmetic, vector construction, FP ops) rather than linearly.
