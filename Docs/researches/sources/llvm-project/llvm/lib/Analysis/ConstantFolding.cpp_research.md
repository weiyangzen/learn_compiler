# Research: sources/llvm-project/llvm/lib/Analysis/ConstantFolding.cpp

Source group: `group-006251-19bdb27b50c9`
Grouped report: `Docs/researches/groups/group-006251-19bdb27b50c9_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ConstantFolding.cpp`
- Purpose: central implementation of LLVM IR constant folding beyond basic `ConstantExpr` simplification, especially where `DataLayout`, target library knowledge, denormal/FP mode behavior, or global-initializer byte interpretation matter.
- Important symbols/configuration: `FoldBitCast` is the major bitcast folder, with explicit poison/undef/byte-lane handling via `foldMixesPoisonBits` and `computePoisonDstLanes`. Load folding flows through `ConstantFoldLoadThroughBitcast`, `ReadDataFromGlobal`, `FoldReinterpretLoadFromConst`, `ConstantFoldLoadFromConst`, and `ConstantFoldLoadFromConstPtr`. Instruction folding funnels through `ConstantFoldInstOperandsImpl`, `ConstantFoldInstruction`, `ConstantFoldConstant`, and opcode-specific helpers. Call folding is gated by `canConstantFoldCallTo`, `DisableFPCallFolding`, `TargetLibraryInfo`, denormal-mode helpers, and large intrinsic/libcall switch tables.
- Dependencies: heavy coupling to IR constant classes, `DataLayout`, `TargetLibraryInfo`, `KnownBits`, denormal/FP environment utilities, and target intrinsic namespaces like NVVM/AMDGPU/X86/WebAssembly/AArch64. Host libc/`fenv` are used for some math folds.
- Integration role: this is a shared semantic engine for optimizers and analyses that need compile-time evaluation of IR instructions, constant globals, GEPs, casts, intrinsics, and recognized libcalls.
- Risks: behavior is very target- and mode-sensitive. Many folds intentionally bail out for scalable types, provenance-sensitive pointer/byte cases, host-libm nondeterminism, strict FP, denorm modes, poison mixing, or large loads. Host-based FP evaluation can diverge from device/runtime semantics, which is why many target-specific exceptions and `AllowNonDeterministic` checks exist.
- Study notes: read top-down in layers: bitcast/load folding, symbolic binop/GEP simplification, instruction folding dispatcher, compare/cast/FP helpers, then call folding. The poison/byte handling and contextual FP rules are the most subtle parts.
