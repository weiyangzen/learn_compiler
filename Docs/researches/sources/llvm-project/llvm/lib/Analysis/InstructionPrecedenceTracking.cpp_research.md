# Research: sources/llvm-project/llvm/lib/Analysis/InstructionPrecedenceTracking.cpp

Source group: `group-006254-d320d4cfa0f0`
Grouped report: `Docs/researches/groups/group-006254-d320d4cfa0f0_research.md`

## `sources/llvm-project/llvm/lib/Analysis/InstructionPrecedenceTracking.cpp`
- Purpose: caches the first “special” instruction per basic block and answers fast queries about whether a block contains such instructions and whether a given instruction is preceded by one.
- Core API: `getFirstSpecialInstruction`, `hasSpecialInstructions`, `isPreceededBySpecialInstruction`, plus cache maintenance hooks `insertInstructionTo`, `removeInstruction`, `removeUsersOf`, and `clear`.
- Cache model: `FirstSpecialInsts` is populated lazily per block. On mutation, the class mostly invalidates by erasing the block entry rather than incrementally repairing order.
- Debug validation: under `NDEBUG` off, `validate`/`validateAll` check cache correctness; hidden flag `-ipt-expensive-asserts` forces full validation on every query.
- Specializations shown: `ImplicitControlFlowTracking::isSpecialInstruction` marks instructions that may not transfer execution to the successor; `MemoryWriteTracking::isSpecialInstruction` marks memory writers except `experimental_widenable_condition`.
- Dependencies/integration: uses `ValueTracking` for control-flow guarantees and `PatternMatch` for intrinsic filtering. It is a reusable local-ordering helper for analyses/transforms that care about implicit control flow or memory writes.
- Risks/study notes: correctness depends on clients calling invalidation hooks whenever tracked blocks change. The cache only tracks the first special instruction, so any misuse after IR mutation can silently skew dominance/precedence reasoning unless debug validation is enabled.
