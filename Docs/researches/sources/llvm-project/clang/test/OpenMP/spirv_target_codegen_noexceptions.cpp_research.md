# Research: sources/llvm-project/clang/test/OpenMP/spirv_target_codegen_noexceptions.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/spirv_target_codegen_noexceptions.cpp`
SPIR-V offload behavior test for C++ exceptions inside `#pragma omp target` when exceptions are disabled on device codegen. The visible logic is `throw "bad"` inside `foo`, but the check asserts device lowering emits `llvm.trap()` followed by `__kmpc_target_deinit`, with no `invoke`, `throw`, or `cxa` usage. Dependencies are exception flags, warning suppression for target exceptions, and SPIR-V device lowering. Risk is silent emission of unsupported EH constructs or missing target deinit on trap paths; study this as a correctness check for fail-stop device behavior.
