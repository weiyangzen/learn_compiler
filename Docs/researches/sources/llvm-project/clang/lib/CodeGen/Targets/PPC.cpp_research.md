# Research: sources/llvm-project/clang/lib/CodeGen/Targets/PPC.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/PPC.cpp`
- Purpose: multiple PPC-family ABIs in one file: AIX XCOFF, PPC32 SVR4, PPC64 SVR4/ELFv2, plus shared DWARF EH register-size logic and complex `va_arg` handling.
- Important symbols: shared helpers `complexTempStructure`, `PPC_initDwarfEHRegSizeTable`; classes `AIXABIInfo`, `PPC32_SVR4_ABIInfo`, `PPC64_SVR4_ABIInfo`; methods `getParamTypeAlignment`, `isPromotableTypeForABI`, `classifyArgumentType`, `classifyReturnType`, `EmitVAArg`, `emitTargetMetadata`.
- Dependencies/integration: depends on OS/ABI mode, soft-float, ELFv2 homogeneous aggregate rules, `TargetClonesAttr` mangling on AIX, `toc-data` diagnostics/attrs for globals, long-double format metadata, and small-struct-return policy derived from `CodeGenOptions`.
- Risks/study notes: this file is dense with ABI forks. Important hotspots are AIX toc-data filtering, PPC32 Darwin vs ELF varargs split, PPC64 right-adjusted aggregate varargs on big-endian, and ELFv2 homogeneous aggregate/2-register return rules. Many behaviors intentionally diverge from generic `DefaultABIInfo`.
