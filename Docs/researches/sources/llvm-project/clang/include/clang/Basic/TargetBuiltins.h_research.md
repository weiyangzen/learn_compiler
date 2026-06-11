# Research: sources/llvm-project/clang/include/clang/Basic/TargetBuiltins.h

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/TargetBuiltins.h`
- Purpose: aggregates target-specific builtin ID namespaces (`ARM`, `AArch64`, `X86`, `RISCV`, `SPIRV`, etc.), mostly via generated `.inc` / `.def` lists, and provides shared flag interpreters like `NeonTypeFlags`, `SVETypeFlags`, and `ImmCheckType`.
- Dependencies/integration/risk: depends on `Builtins.h`, LLVM math helpers, and many generated target include files; it is central to frontend builtin numbering and overload/type decoding. Risks are numbering/order stability, generated-file consistency, and complexity in flag decoding classes where bit assignments must match external generators exactly.
