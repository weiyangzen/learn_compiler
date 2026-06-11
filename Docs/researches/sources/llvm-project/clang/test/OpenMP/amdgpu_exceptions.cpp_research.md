# Research: sources/llvm-project/clang/test/OpenMP/amdgpu_exceptions.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgpu_exceptions.cpp`
Purpose: diagnostic policy test for try/throw/catch in AMDGPU OpenMP device compilation. Important symbol is `foo()` inside `declare target`; under offload compilation, `try` and `throw` should only warn via `-Wopenmp-target-exception`, but in plain AMDGPU compilation with exceptions disabled they should error. Dependencies are static analyzer invocation, warning gating, and the special OpenMP offload exception policy. Risk/study note: the key behavior is “warn and ignore catch semantics on device offload,” not actual EH support.
