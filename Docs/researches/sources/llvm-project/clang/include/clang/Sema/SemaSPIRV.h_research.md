# Research: sources/llvm-project/clang/include/clang/Sema/SemaSPIRV.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaSPIRV.h`
Very thin SPIR-V target-specific semantic layer. It exposes only `CheckSPIRVBuiltinFunctionCall`, implying this header is a minimal adapter from generic builtin call checking into SPIR-V-specific rules. Dependencies are `TargetInfo`, `CallExpr`, and `SemaBase`; integration role is straightforward target plug-in dispatch. Study note: if researching SPIR-V sema behavior, this header is only the interface choke point, not the policy detail.
