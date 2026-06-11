# Research: sources/llvm-project/llvm/lib/CodeGen/MachineFunctionSplitter.cpp

Source group: `group-006290-4f74a99ddbba`
Grouped report: `Docs/researches/groups/group-006290-4f74a99ddbba_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunctionSplitter.cpp`
- Purpose: profile-guided MIR transformation that marks cold blocks into separate basic-block sections so the cold part of a function can be laid out into `.text.unlikely.*`.
- Important symbols/configuration: hidden CLIs `mfs-psi-cutoff`, `mfs-count-threshold`, `mfs-split-ehcode`; helpers `setDescendantEHBlocksCold`, `finishAdjustingBasicBlocksAndLandingPads`, `isColdBlock`; pass `MachineFunctionSplitter`.
- Dependencies: `MachineBlockFrequencyInfo`, `ProfileSummaryInfo`, EH utilities, basic-block-sections utilities/profile reader, `TargetInstrInfo`.
- Integration role: late layout-oriented optimization using basic-block section IDs, block renumbering, branch-fixup sorting, and landing-pad offset adjustment.
- Risks: behavior diverges for instrumentation vs sample profiles; it skips when `-basic-block-sections=all` or target says splitting is unsafe; EH splitting has special all-or-nothing logic for landing pads unless forced by `mfs-split-ehcode`.
- Study notes: section marking is simple; the key is the gating logic around profile quality and target safety. `finishAdjustingBasicBlocksAndLandingPads` is the final layout/CFG repair step.
