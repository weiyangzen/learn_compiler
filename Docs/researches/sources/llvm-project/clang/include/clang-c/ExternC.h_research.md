# Research: sources/llvm-project/clang/include/clang-c/ExternC.h

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/include/clang-c/ExternC.h`
Utility macro header wrapping declarations in `extern "C"` and, when building under Clang, temporarily upgrading `-Wstrict-prototypes` to an error. Important macros are `LLVM_CLANG_C_EXTERN_C_BEGIN/END` and the strict-prototype wrappers. Integration role is ABI hygiene for all public C headers.
