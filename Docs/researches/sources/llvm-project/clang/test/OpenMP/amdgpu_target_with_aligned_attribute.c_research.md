# Research: sources/llvm-project/clang/test/OpenMP/amdgpu_target_with_aligned_attribute.c

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgpu_target_with_aligned_attribute.c`
Purpose: verifies that a pointer local declared with `__attribute__((aligned(64)))` does not break AMDGCN target/teams/distribute/parallel-for outlining and capture. Important symbol is `write_to_aligned_array(int *a, int N)` and local `aptr`; checks focus on outlined kernel signatures, captured `aptr`, and normal loop lowering rather than emitting special alignment IR. Dependencies are C attribute handling, map clause lowering, distribute+parallel outlining, and AMDGCN offload ABI. Risk/study note: this guards interaction between frontend alignment attributes and offload capture lowering.
