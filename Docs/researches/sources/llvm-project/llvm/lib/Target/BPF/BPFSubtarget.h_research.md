# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFSubtarget.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFSubtarget.h`
Declares the subtarget object and stores all per-target feature state shared across instruction info, lowering, frame lowering, and DAG info. Key data are endian state, jump/ALU feature flags, misaligned-access allowance, and v4 instruction toggles, plus owned GlobalISel helper objects. The accessors here are heavily used across the rest of the subset, making this header the canonical source for “what feature gate controls this code path?”. It also shows that BPF currently uses a single subtarget instance from the target machine rather than per-function variants.
