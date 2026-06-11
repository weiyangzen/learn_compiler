# Research: sources/llvm-project/clang/test/OpenMP/target_indirect_codegen.cpp

Source group: `group-005924-bf8082418c5f`
Grouped report: `Docs/researches/groups/group-005924-bf8082418c5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_indirect_codegen.cpp`
- Purpose: codegen test for `#pragma omp declare target ... indirect` and indirect function-pointer calls inside target regions across AMDGCN and SPIR-V devices.
- Important symbols/configuration: functions `foo`, `bar`, `baz`, `unused`, `disabled`; global function-pointer carriers `indirect_baz`, `indirect_bar`, `indirect_foo`, `indirect_array`, and structs holding function pointers. `main` maps these and invokes them inside a target region.
- Dependencies: dual host/device compilation with host IR handoff, OpenMP 5.1, visibility control, `FileCheck` prefixes `HOST`, `DEVICE`, `SPIRV`, and device helper `__llvm_omp_indirect_call_lookup`.
- Integration role: verifies that indirect-call-capable declare-target entries are emitted into offload tables and resolved on device through the runtime lookup mechanism rather than direct calls from mapped function pointers.
- Risks/study notes: `indirect(false)` on `disabled` and the unused `unused()` case show selection boundaries; the test also checks metadata/offloading-entry emission, so it spans both symbol registration and call lowering.
