# Research: sources/llvm-project/clang/test/OpenMP/amdgpu_throw.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgpu_throw.cpp`
Purpose: narrow warning-policy test for a `throw` inside `declare target` on AMDGPU. Important symbol is `foo()` throwing `404`; offload mode should warn when `-Wopenmp-target-exception` is enabled, while plain AMDGPU compilation without exceptions should reject it. Dependencies are the same exception-policy hooks as the try/catch tests. Risk/study note: this isolates throw-only handling from catch semantics.
