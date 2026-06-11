# Research: sources/llvm-project/llvm/lib/CodeGen/MIRSampleProfile.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRSampleProfile.cpp`
- Purpose: loads flow-sensitive sample profiles onto machine CFGs, propagates weights through MIR, and writes branch probabilities back to `MachineBasicBlock` successors. The main worker is `MIRProfileLoader`, derived from `SampleProfileLoaderBaseImpl<MachineFunction>`.
- Important symbols/config: debug/view flags such as `show-fs-branchprob`, `fs-profile-debug-prob-diff-threshold`, `fs-viewbfi-before`, `fs-viewbfi-after`; `extractProbe` converts MIR pseudo-probe instructions into `PseudoProbe`; `afdo_detail::IRTraits<MachineBasicBlock>` specializes the generic AFDO utility layer for MIR. `setFSPass` selects discriminator bit ranges via `getFSPassBitBegin/End`.
- Dependencies/integration: requires `MachineBlockFrequencyInfo`, dominator/postdominator trees, loop info, and optimization remark emitter. `doInitialization` constructs a `SampleProfileReader`, validates probe-based profiles with `PseudoProbeManager`, and `runOnFunction` rejects non-FS profiles before calling inherited weight propagation and local `setBranchProbs`.
- Risks/study notes: branch weights are downscaled to `uint32_t` for `BranchProbability`, so very large counts lose precision. `setBranchProbs` silently replaces mismatched block weight totals with summed edge weights, which is practical but can hide upstream inconsistencies. `computeDominanceAndLoopInfo` is explicitly specialized as a no-op for `MachineFunction`, so all needed analyses must already be provided externally.
