# Research: sources/llvm-project/llvm/include/llvm/ABI/TargetInfo.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm/ABI/TargetInfo.h`
- Purpose: abstract target-specific ABI policy layer over `FunctionInfo`.
- Important symbols/config: `RecordArgABI` enum, `ABICompatInfo` feature flags for compatibility behavior, abstract `TargetInfo::computeInfo`, helper predicates (`isPassByRef`, `isPromotableInteger`, `isAggregateTypeForABI`, `getNaturalAlignIndirect`, `getRecordArgABI`), and factory `createBPFTargetInfo`.
- Dependencies/integration: depends on `FunctionInfo.h` and `Types.h`; this is the policy engine that fills `FunctionInfo` based on ABI rules for a target.
- Risks/study notes: compatibility knobs are explicit but currently mostly default-only; `fromVersion` is a TODO stub, so versioned ABI emulation is not yet implemented here. Only BPF has a visible factory in this subset, so target coverage is not inferable from this header alone.
