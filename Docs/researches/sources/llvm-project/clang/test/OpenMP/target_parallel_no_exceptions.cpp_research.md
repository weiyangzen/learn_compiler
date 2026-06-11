# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_no_exceptions.cpp

Source group: `group-005938-5652cec438d4`
Grouped report: `Docs/researches/groups/group-005938-5652cec438d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_no_exceptions.cpp`
- Purpose: device-codegen regression test ensuring OpenMP target lowering does not introduce exception-style LLVM IR (`invoke`) for a simple lambda inside a `target` region.
- Important symbols/configuration: host bitcode is first emitted for PPC64LE, then target-device IR is emitted for `nvptx64`, `amdgcn`, and `spirv64`; `CHK-EXCEPTION-NOT: invoke` is the only asserted property.
- The source is intentionally tiny: `test_increment` contains a `#pragma omp target` region that immediately invokes a no-op lambda, and `main` just calls it.
- Dependencies/integration: relies on offloading pipeline flags `-fopenmp-is-target-device` and `-fopenmp-host-ir-file-path`; this is about LLVM IR shape on device targets, not user-visible diagnostics.
- Integration role: guards ABI/codegen expectations for GPU/SPIR-V targets where exception machinery is undesirable or unsupported in offloaded code paths.
- Risks: the test is narrow; it only proves absence of `invoke`, not broader EH metadata cleanliness. Still, it is valuable because an accidental change to lambda/lowering code could reintroduce exception edges.
- Study notes: this is a good “smoke test” example of how Clang builds device IR from a host-produced offload artifact without checking the full offload protocol.
