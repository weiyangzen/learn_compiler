# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperArtifacts.cpp

Source group: `group-006279-618b9a68a397`
Grouped report: `Docs/researches/groups/group-006279-618b9a68a397_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperArtifacts.cpp`
- Purpose: small artifact cleanups for `G_MERGE_VALUES`, recognizing two-lane merges where the high lane is `undef` or zero and replacing them with a cheaper/extending form.
- Important symbols: `CombinerHelper::matchMergeXAndUndef`, `matchMergeXAndZero`; both capture a `BuildFnTy` that rebuilds the result as `G_ANYEXT` or `G_ZEXT`.
- Dependencies/configuration: relies on typed virtual registers via `MachineRegisterInfo`, `GMerge` typed wrappers, `MachineIRBuilder`, and legality gating through `isLegalOrBeforeLegalizer`.
- Integration role: runs inside GlobalISel combine/legalization flow to erase legalization artifacts before or during legalizer-sensitive phases; preserves destination register while changing producer opcode.
- Risks/study notes: code asserts exactly 2 merge sources, so it intentionally only handles the simple low-byte/high-byte pattern; correctness depends on source ordering matching low bits first; `matchMergeXAndZero` assumes constant-zero producer has already been pattern-matched by caller rather than rechecking here.
