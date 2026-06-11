# Research: sources/llvm-project/clang/lib/CodeGen/Targets/ARM.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/ARM.cpp`
- Purpose: ARM-specific ABI lowering plus target-function attribute emission. `ARMABIInfo` decides calling convention, arg/return passing, homogeneous aggregates, vector legality, and `va_arg`; `ARMTargetCodeGenInfo`/`WindowsARMTargetCodeGenInfo` attach EH, branch-protection, interrupt, and Windows linker/probe metadata.
- Important symbols: `isEABI`/`isEABIHF`, `getLLVMDefaultCC`, `getABIDefaultCC`, `setCCs`, `classifyArgumentType`, `classifyReturnType`, `classifyHomogeneousAggregate`, `isIllegalVectorType`, `shouldIgnoreEmptyArg`, `EmitVAArg`. WatchOS special case is `ARMABIKind::AAPCS16_VFP`.
- Dependencies/integration: relies on `TargetInfo`, `CodeGenOpts().FloatABI`, `LangOptions` ABI-compat mode, C++ ABI record classification, `ParsedTargetAttr`, LLVM calling-conv IDs, and backend attrs like `"interrupt"`, `"save-fp"`, stack alignment, and branch-protection attrs.
- Risks/study notes: many ABI forks interact: APCS vs AAPCS vs VFP, softfp affects BF16/FP16 vector coercion, Android preserves legacy vector ABI, empty C++ records changed after Clang 19 compatibility gate, and variadics intentionally fall back to base ABI except some watchOS aggregate handling.
