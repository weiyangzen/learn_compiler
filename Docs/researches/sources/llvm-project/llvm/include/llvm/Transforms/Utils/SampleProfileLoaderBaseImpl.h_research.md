# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SampleProfileLoaderBaseImpl.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SampleProfileLoaderBaseImpl.h`
Purpose: major shared implementation for sample-profile loading/propagation, including pseudo-probe correlation, block/edge weight computation, coverage tracking, and propagation/inference logic. Important symbols include `PseudoProbeManager`, `skipProfileForFunction`, `buildTopDownFuncOrder`, and templated `SampleProfileLoaderBaseImpl` with block/edge maps, dominance/loop info, weight propagation, sample lookup, and coverage emission. Dependencies are extensive: debug info, CFG/dominance/loop/postdom, lazy call graph, sample profile reader/data structures, pseudo probes, command-line flags, and `SampleProfileInference`. Risk/study note: two distinct modes are visible: traditional heuristic propagation and `SampleProfileUseProfi` flow-based inference; callers and reviewers need to track which path is active.
