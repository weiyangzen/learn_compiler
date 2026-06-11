# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64ConditionalCompares.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ConditionalCompares.cpp`

Purpose: forms AArch64 conditional compares (`CCMP/CCMN/FCCMP`) by merging a compare block into its dominating predecessor to reduce branching and sometimes code size.

Important symbols/configuration:
- `SSACCmpConv` encapsulates structural legality: `Head`, `CmpBB`, `Tail`, `CmpMI`, branch condition parsing, PHI checks, speculation checks.
- `findConvertibleCompare` accepts compare aliases, floating compares, and some `CBZ/CBNZ` terminators.
- `canSpeculateInstrs` forbids live-ins, PHIs, loads, unsafe motion, and extra NZCV clobbers; bounded by CLI `aarch64-ccmp-limit` unless `aarch64-stress-ccmp`.
- `convert` rewrites CFG, updates PHIs/probabilities, materializes explicit compares for `CBZ/CBNZ` heads if needed, and emits the appropriate `CCMP*`/`FCCMP*`.
- `AArch64ConditionalComparesImpl::shouldConvert` applies heuristics using `MachineTraceMetrics`, `MachineBranchProbabilityInfo`, `MCSchedModel`, and `hasMinSize()`.

Dependencies/integration:
- Requires branch probability, dominator tree, loop info, and trace metrics analyses.
- Updates dominator tree and loop info after block deletion; invalidates trace metrics around affected blocks.
- Supports both legacy and new PM forms.

Risks:
- Transformation is CFG-invasive and speculates instructions; legality depends on conservative but nontrivial checks.
- Tail PHIs must be trivial; nontrivial if-conversion is explicitly unimplemented.
- `parseCond` excludes `TBZ/TBNZ` conversions in this pass even though some compare branches are handled elsewhere.

Study notes:
- `expectedCodeSizeDelta` is used only when `minsize` matters; otherwise latency/resource heuristics dominate.
- The triangle pattern is strict: `Head` branches to `CmpBB` and `Tail`, `CmpBB` branches to `Tail`, and `CmpBB` must have one predecessor.
