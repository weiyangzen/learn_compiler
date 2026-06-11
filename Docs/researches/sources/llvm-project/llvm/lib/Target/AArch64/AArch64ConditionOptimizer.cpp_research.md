# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64ConditionOptimizer.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ConditionOptimizer.cpp`

Purpose: canonicalizes nearby compare+conditional-consumer pairs so they compare against the same immediate, enabling later CSE of redundant compares.

Important symbols/configuration:
- `CmpInfo` carries rewritten immediate/opcode/condition.
- `CmpCondPair` binds a compare instruction to its consuming branch/select and cached condition code.
- `canAdjustCmp` requires immediate compares with dead destinations and safe immediate range.
- `getAdjustedCmpInfo`, `getComplementOpc`, `getAdjustedCmp` implement inclusive/exclusive boundary rewrites.
- `PairSHT` (`ScopedHashTable`) tracks prior compare/condition pairs by normalized register through dominator traversal.

Dependencies/integration:
- Requires `MachineDominatorTree`; pass walks dominator tree pre-order and uses scoped state so earlier dominating pairs are visible in children.
- Recognizes conditional users via `AArch64InstrInfo::findCondCodeUseOperandIdxForBranchOrSelect`.
- New PM preserves CFG analyses on change.

Risks:
- Only handles ordered `GT/GE/LT/LE/HI/HS/LO/LS` style conditions and only immediate `CMP/CMN` aliases (`SUBS/ADDS` immediate forms).
- Local block logic cancels optimization if one compare feeds multiple conditionals, or if NZCV is read/clobbered unexpectedly.
- Care around `CMN` negative-immediate normalization and wraparound is subtle; unsigned wrap cases explicitly bail.

Study notes:
- Two optimization modes are implemented: same-direction thresholds differing by 1, and opposite-direction thresholds differing by 2.
- Final pending pair is only committed if `NZCV` is not live out of the block, avoiding silent cross-block semantic changes.
