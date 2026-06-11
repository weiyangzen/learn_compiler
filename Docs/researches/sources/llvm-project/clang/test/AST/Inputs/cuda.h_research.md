# Research: sources/llvm-project/clang/test/AST/Inputs/cuda.h

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/Inputs/cuda.h`
- Purpose: minimal CUDA/HIP support header used by AST tests, providing enough attribute macros, `dim3`, stream/error typedefs, launch configuration declarations, and placement-new overloads for host/device parsing.
- Important symbols are CUDA/HIP attribute macros, `dim3`, conditional HIP vs CUDA APIs (`hipConfigureCall` / `cudaConfigureCall`, push-call helpers, `*LaunchKernel`), and host/device placement `operator new/new[]`. Integration role is test scaffolding, not full runtime emulation; study point is that it deliberately prioritizes parser compatibility and AST shape over implementation completeness.
