# Research: sources/llvm-project/clang/test/CodeGen/RISCV/bfloat-mangle.cpp

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/bfloat-mangle.cpp`
- Purpose: verifies C++ name mangling for a function taking `__bf16` on RISC-V.
- Important symbols/config: single function `void foo(__bf16)`; expected mangled name `_Z3fooDF16b`.
- Dependencies/integration: depends on Clang C++ mangler and LLVM IR parameter type `bfloat`.
- Observed behavior: both RV32 and RV64 use the same mangled symbol and the same simple IR signature.
- Risks/study notes: tiny file, but it locks down ABI-surface stability for overload resolution and linkage. If `__bf16` mangling changes, this is the regression tripwire.
