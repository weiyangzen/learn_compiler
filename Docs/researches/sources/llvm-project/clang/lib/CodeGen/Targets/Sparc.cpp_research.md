# Research: sources/llvm-project/clang/lib/CodeGen/Targets/Sparc.cpp

Source group: `group-004897-d8f90294772f`
Grouped report: `Docs/researches/groups/group-004897-d8f90294772f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/Sparc.cpp`
- Purpose: implements Clang CodeGen ABI lowering for SPARC v8 and v9, plus target hooks for return-address encoding and DWARF EH register size tables.
- Important symbols: `SparcV8ABIInfo` special-cases `_Complex` and `long double`; `SparcV9ABIInfo::classifyType()` drives register vs indirect passing; `CoerceBuilder` synthesizes coercion structs for small aggregates so LLVM can preserve SPARC register class rules; `SparcV9TargetCodeGenInfo::initDwarfEHRegSizeTable()` hardcodes EH register byte widths.
- Dependencies: `ABIInfoImpl.h`, `TargetInfo.h`, `CodeGenFunction`, LLVM `DataLayout`, `StructLayout`, `Type`; relies on generic helpers like `getNaturalAlignIndirect`, `isAggregateTypeForABI`, `emitVoidPtrVAArg`, `AssignToArrayRange`.
- Integration role: selected by `createSparcV8TargetCodeGenInfo()` / `createSparcV9TargetCodeGenInfo()` and used when Clang lowers SPARC calls, returns, varargs, EH metadata, and builtin return-address semantics.
- Risks: ABI logic is highly layout-sensitive. `CoerceBuilder` only exposes aligned float/pointer members and otherwise falls back silently; wrong `RegOffset` accounting or padding decisions would miscompile interop with other compilers. Return-address offsets differ between aggregate and non-aggregate returns on v8, which is easy to regress.
- Study notes: for v9, follow `classifyType()` in order: size cutoff, enum/bitint promotion, scalar direct passing, C++ non-trivial object indirection, then aggregate coercion. The comments around the “parameter array” and mixed int/float struct example explain the unusual `inreg` behavior.
