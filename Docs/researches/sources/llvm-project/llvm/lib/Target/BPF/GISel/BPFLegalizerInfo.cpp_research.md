# Research: sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFLegalizerInfo.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFLegalizerInfo.cpp`
Purpose: skeletal GlobalISel legalizer setup. Important symbol: constructor only calls `getLegacyLegalizerInfo().computeTables()`. Integration role: the class exists so the target can plug into GlobalISel, but no BPF-specific legalization actions are described here. Risk: functionality depends on defaults/generated state, so unsupported generic ops are likely common.
