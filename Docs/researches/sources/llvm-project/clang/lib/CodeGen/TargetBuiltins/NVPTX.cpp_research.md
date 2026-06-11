# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/NVPTX.cpp

Source group: `group-004894-4e11d74efa31`
Grouped report: `Docs/researches/groups/group-004894-4e11d74efa31_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/NVPTX.cpp`
- Purpose: implements a large amount of NVPTX/NVVM builtin lowering, including atomics, cache/global loads, MMA fragment load/store/multiply, half/bfloat math, async copy, barriers, and cluster builtins.
- Important symbols: `NVPTXMmaLdstInfo` and `NVPTXMmaInfo` encode builtin-to-intrinsic variant selection for WMMA/MMA operations; helpers like `MakeLdu`, `MakeLdg`, `MakeScopedAtomic`, `MakeCpAsync`, `EnsureNativeHalfSupport`, `MakeHalfType`, and `MakeFMAOOB` factor repeated lowering logic.
- Dependencies: `CGBuiltin.h` for generic atomic helpers, `llvm/IR/IntrinsicsNVPTX.h`, target/language options from `CGM.getContext()`, and exact LLVM intrinsic overload selection through `CGM.getIntrinsic(...)`.
- Integration role: this file is the bridge between CUDA-style builtin APIs and NVVM IR conventions. It rewrites pointer/value argument order, selects overloads from constant layout/satfinite arguments, materializes tuple returns into stores, and emits many backend-recognized intrinsics directly.
- Risks: many paths require compile-time constant operands (`layout`, `satf`, `isColMajor`) and return `nullptr` when not constant or unsupported; MMA lowering hardcodes fragment element counts and 4-byte aligned loads/stores; native half support is explicitly diagnosed; `MakeCpAsync`’s `SrcSize` parameter is unused in visible code.
- Study notes: the MMA sections are the most ABI-sensitive part. They define how fragment arrays in C/C++ memory are packed into intrinsic operand lists and how multi-result intrinsics are unpacked back into memory.
