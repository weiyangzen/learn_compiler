# Research: sources/llvm-project/clang/test/Driver/sycl-offload-jit-xarch.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sycl-offload-jit-xarch.cpp`
Purpose: verifies `-Xarch_spirv64` routes device-only options into SYCL device compilation and device-linker arguments. Important examples are `-O3` becoming `--device-compiler=...=-O3` and `-Wl,-lfoo` becoming `--device-linker=...=-lfoo`; integration role is per-architecture option partitioning in heterogeneous SYCL builds. Risk: architecture-scoped option routing is easy to drop during driver refactors.
