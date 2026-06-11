# Research: sources/llvm-project/clang/test/OpenMP/target_attribute_convergent.cpp

Source group: `group-005918-cf287789f15b`
Grouped report: `Docs/researches/groups/group-005918-cf287789f15b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_attribute_convergent.cpp`
- Purpose: verifies that a `declare target` function compiled for NVPTX gets the LLVM `convergent` attribute.
- Important symbols/configuration: `#pragma omp declare target` around `void foo() {}`, compiled with `-fopenmp-is-target-device` for both `nvptx64` and `nvptx`.
- Dependencies: target-device OpenMP codegen, NVPTX triples, LLVM IR emission, and FileCheck on function attributes.
- Integration role: guards backend ABI/codegen metadata needed for device execution semantics on GPU targets.
- Risks: small but brittle against backend attribute policy changes or visibility spelling changes (`define hidden`, attribute set numbering).
- Study notes: this is a pure IR-attribute regression, not a runtime/offloading test.
