# Research: sources/llvm-project/llvm/lib/Target/ARM/A15SDOptimizer.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/A15SDOptimizer.cpp`
ARM, not ARC: a pre-regalloc machine pass optimizing Cortex-A15 SPR-to-DPR/QPR dataflow by rewriting partial-register patterns into better NEON/VFP forms. It is included in this work item but is unrelated to ARC backend integration.

Important behavior:
- Detects partial DPR/QPR writes caused by `COPY`, `INSERT_SUBREG`, or `REG_SEQUENCE` from SPRs.
- Tracks through copies/PHIs, finds DPR/QPR consumers, and rewrites with helpers like `createDupLane`, `createVExt`, `createRegSequence`, `createInsertSubreg`, and `createImplicitDef`.
- `optimizeSDPattern` chooses special-case rewrites when lanes are undefined or when the source already came from a compatible super-register.
- Dead old instructions are recursively collected in `DeadInstr` and erased after traversal.

Dependencies:
- Uses ARM register classes (`SPRRegClass`, `DPRRegClass`, `QPRRegClass`, `DPairRegClass`), NEON availability checks from `ARMSubtarget`, and many generic machine-register queries.

Risks / study notes:
- Highly dependent on correct subregister lane reasoning (`ssub_0`, `ssub_1`, `dsub_0`, `dsub_1`).
- The pass rewrites virtual-register uses after gathering them, so register-class constraining is critical.
- Good comparative study material for machine-level peephole optimization patterns, but it does not interact with the ARC code in this subset.
