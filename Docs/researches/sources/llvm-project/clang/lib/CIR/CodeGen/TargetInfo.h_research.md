# Research: sources/llvm-project/clang/lib/CIR/CodeGen/TargetInfo.h

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/TargetInfo.h`
- Purpose: declares the target abstraction used by CIR codegen for ABI queries, address spaces, and target-specific global/function attributes.
- Important symbols: `TargetCIRGenInfo`, `ABIInfo`, helpers `isEmptyFieldForLayout` / `isEmptyRecordForLayout`, virtual hooks `supportsLibCall`, `getGlobalVarAddressSpace`, `getCIRAllocaAddressSpace`, `isNoProtoCallVariadic`, `setTargetAttributes`, `isScalarizableAsmOperand`, `adjustInlineAsmType`, and factory declarations for AMDGPU/X8664/NVPTX/SPIRV.
- Dependencies: `ABIInfo.h`, `CIRGenTypes.h`, MLIR memory-space interfaces, CIR attrs/ops enums, Clang address-space types.
- Integration role: common contract between generic CIR codegen and per-target implementations in `TargetInfo.cpp` and `Targets/*.cpp`.
- Risks: much behavior defaults to conservative no-op implementations, so unsupported targets may compile but miss required ABI metadata unless factory selection is correct elsewhere.
- Study notes: this file defines the extension points. The comments on `isNoProtoCallVariadic` are especially useful for understanding ABI-sensitive call lowering constraints.
