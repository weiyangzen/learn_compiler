# Research: sources/llvm-project/clang/test/OpenMP/target_visibility.cpp

Source group: `group-005978-dac1a9afda69`
Grouped report: `Docs/researches/groups/group-005978-dac1a9afda69_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_visibility.cpp`
Purpose: target-device LLVM IR visibility regression for `declare target` entities under NVPTX, AMDGCN, and SPIR-V device compilation. Important symbols are `A`, `B::bar`, `B::sbar`, hidden globals `x`/`y`, and FileCheck expectations for `hidden` vs `protected` linkage/visibility on functions and globals; dependencies are device-side codegen and visibility propagation from source attributes plus `declare target`. Integration role: ensures offload device objects preserve intended symbol visibility, which matters for linker behavior and ABI exposure on device images. Risk is backend- or target-specific visibility defaults silently changing and breaking cross-target consistency.
