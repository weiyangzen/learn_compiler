# Research: sources/llvm-project/clang/test/PCH/Inputs/cuda.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/cuda.h`
Purpose: minimal CUDA surface header for testing PCH with CUDA syntax. Important symbols are CUDA attribute macros, `dim3`, `cudaStream_t`, and `cudaConfigureCall`. Dependencies/integration: CUDA host/device attributes, default arguments, and AST serialization without requiring full CUDA headers. Risk/study note: deliberately skeletal; only enough declarations to exercise parser/sema paths.
