# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIPostRABundler.cpp

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPostRABundler.cpp`
- Purpose: post-RA pass that bundles adjacent memory instructions into clauses so later scheduling/legalization does not separate them.
- Important symbols: `isBundleCandidate()`, `canBundle()`, `isDependentLoad()`, `collectUsedRegUnits()`, and `MemFlags` selecting AMDGPU memory classes (`MTBUF`, `MUBUF`, `SMRD`, `DS`, `FLAT`, `MIMG`, `VIMAGE`, `VSAMPLE`).
- Behavior: scans each MBB, skips blocks containing `SCHED_GROUP_BARRIER`/`IGLP_OPT`, groups same-kind adjacent loads or stores when later loads are not dependent on earlier defs, and removes certain synthetic post-clause `KILL` instructions if their reg-units are fully covered by bundle uses.
- Dependencies: `GCNSubtarget` for register info, `finalizeBundle`, register-unit APIs, and AMDGPU target-specific TSFlags.
- Integration role: very late scheduling/protection pass after register allocation; preserves all analyses in both PMs.
- Risks/study notes: bundling criterion is intentionally conservative and only tracks first explicit defs for dependency suppression. Meta instructions may appear inside a bundle region; comments note reliance on a later memory legalizer to unbundle as needed.
