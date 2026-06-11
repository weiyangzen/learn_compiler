# Research: sources/llvm-project/clang/test/Headers/spirv_ids.cpp

Source group: `group-005826-46b55f8ebd64`
Grouped report: `Docs/researches/groups/group-005826-46b55f8ebd64_research.md`

## `sources/llvm-project/clang/test/Headers/spirv_ids.cpp`
Purpose: verify SPIR-V builtins for IDs, ranges, and subgroup queries lower correctly on `spirv32`, `spirv64`, and `nvptx64`. Important symbols/config: `test_id_and_range`, many `__spirv_BuiltIn*` calls, width-specific `llvm.spv.*.i32/i64` checks, and NVPTX symbol-call checks. Dependencies: `__clang_spirv_builtins.h`, SYCL/OpenCL-style device compilation. Integration role: exercises the builtin header as a stable frontend-to-IR contract across multiple device targets. Risks/study: dimension-indexed calls and return-width selection are the core fragile points.
