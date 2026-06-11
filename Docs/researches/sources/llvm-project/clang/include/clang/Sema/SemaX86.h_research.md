# Research: sources/llvm-project/clang/include/clang/Sema/SemaX86.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaX86.h`
X86 target-sema surface for intrinsic/builtin argument validation and a few target attributes. Notable validators are `CheckBuiltinRoundingOrSAE`, `CheckBuiltinGatherScatterScale`, the AMX tile-related checks (`CheckBuiltinTileArguments*`), the umbrella `CheckBuiltinFunctionCall`, plus `handleAnyInterruptAttr`, `handleForceAlignArgPointerAttr`, and `checkTargetClonesAttr`. Dependencies are lightweight (`TargetInfo`, `ParsedAttr`, `ArrayRef<int>`, `CallExpr`); integration is the usual target dispatch path from generic Sema into X86-specific ISA semantics. Risk is especially high for intrinsic argument invariants because rounding controls, scale factors, and AMX tile operand constraints directly encode ISA requirements.
