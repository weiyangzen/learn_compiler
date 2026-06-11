# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_save_temps.c

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_save_temps.c`
Purpose: checks `-save-temps=cwd` workflow for AMDGCN OpenMP offloading, including preprocessing the device-side temporary and reusing it in the target-device compile. Important symbol is `test_amdgcn_save_temps()` with a simple `#pragma omp target` loop; FileCheck only verifies the outlined kernel is emitted from the saved temporary. Dependencies are driver/frontend temp-file naming and host IR handoff via `-fopenmp-host-ir-file-path`. Risk/study note: this is build-pipeline coverage rather than semantic/codegen detail.
