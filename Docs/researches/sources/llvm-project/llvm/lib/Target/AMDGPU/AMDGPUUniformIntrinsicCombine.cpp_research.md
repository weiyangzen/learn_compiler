# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUniformIntrinsicCombine.cpp

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUniformIntrinsicCombine.cpp`
- **Purpose:** Function pass that simplifies specific AMDGPU intrinsics when arguments are statically uniform.
- **Important symbols/configuration:** `optimizeUniformIntrinsic()` handles `amdgcn_permlane64`, `amdgcn_readlane`, `amdgcn_ballot`, and `amdgcn_wave_shuffle`. `isDivergentUseWithNew()` augments `UniformityInfo` with a local tracker so newly created instructions can participate in the same run.
- **Dependencies:** Requires `UniformityAnalysis`; legacy form also requires `TargetPassConfig`. Uses IR mutation helpers and pattern matching for `icmp` folding around ballot.
- **Integration role:** It is inserted from target-machine pipeline setup and reduces unnecessary lane/shuffle intrinsics before instruction selection, relying on later backend fixes (`v_readfirstlane` insertion for convergent consumers) if static uniformity becomes insufficient.
- **Risks:** The transform assumes dynamic uniformity correctness is preserved even if static uniformity reasoning later changes. Ballot simplification only rewrites certain `icmp` patterns; partial use patterns may leave mixed results. Rewriting `wave_shuffle` to `readlane` depends on exact signature compatibility.
- **Study notes:** The key semantic choice is deliberate non-folding of `readfirstlane` with uniform inputs, because frontends may use it to force SGPR copies and avoid waterfall loops.
