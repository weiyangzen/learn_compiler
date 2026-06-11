# Research: sources/llvm-project/llvm/include/llvm-c/ExternC.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/ExternC.h`
- Purpose: macro wrapper for C linkage and Clang strict-prototype diagnostics across C/C++ compilation modes.
- Important symbols: `LLVM_C_EXTERN_C_BEGIN`, `LLVM_C_EXTERN_C_END`, plus `LLVM_C_STRICT_PROTOTYPES_BEGIN/END`.
- Dependencies/integration: nearly every `llvm-c` header in this subset uses it to standardize `extern "C"` and diagnostic behavior.
- Risks/study notes: it is purely preprocessor infrastructure, but it shapes all downstream ABI declarations. The Clang-only `-Wstrict-prototypes` promotion to error can surface declaration quality issues in included headers.
