# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerMemIntrinsics.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerMemIntrinsics.h`
Purpose: declares loop-based lowering utilities for `memcpy`, `memmove`, `memset`, `memset_pattern`, and atomic memcpy intrinsics. Important APIs split by known vs unknown size creation (`createMemCpyLoopKnownSize`, `createMemCpyLoopUnknownSize`) and direct expansion wrappers (`expandMemCpyAsLoop`, `expandMemMoveAsLoop`, `expandMemSetAsLoop`, `expandAtomicMemCpyAsLoop`). Dependencies include memory intrinsic instruction classes, `TargetTransformInfo`, `ScalarEvolution`, alignment types, and optional atomic/trip-count knobs. Risk/study note: the expansion functions do not delete the original intrinsic, so callers must manage replacement/erasure sequencing.
