# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFTargetTransformInfo.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFTargetTransformInfo.h`
Provides BPF-specific TTI overrides on top of `BasicTTIImplBase`. Cost modeling is intentionally simple: sign-extended 32-bit immediates are free, `select` is given a large cost via `SCEVCheapExpansionBudget`, `add` gets slightly penalized for reciprocal-throughput cost, and memcmp expansion prefers load sizes `{8,4,2,1}` with a target-provided max load count. Dependencies are the subtarget and target lowering (`TLI`) for feature-aware decisions. This file matters for optimizer behavior upstream of codegen: it nudges LLVM away from patterns BPF handles poorly, especially selects and large memcmp expansions.
