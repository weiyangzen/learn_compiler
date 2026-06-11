# Research: sources/llvm-project/clang/test/OpenMP/amdgpu_try_catch.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgpu_try_catch.cpp`
Purpose: warning-policy test for `try/catch` without `throw` in AMDGPU offload mode. Important symbol is `foo()` with `error` set in try/catch; offload mode should warn that catch is ignored, while non-offload AMDGPU without exceptions should error on `try`. Dependencies are the same OpenMP-target-exception diagnostic path plus static analyzer execution. Risk/study note: this distinguishes unsupported catch semantics from unsupported throw lowering.
