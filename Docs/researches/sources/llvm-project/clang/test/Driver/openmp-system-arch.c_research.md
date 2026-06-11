# Research: sources/llvm-project/clang/test/Driver/openmp-system-arch.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/openmp-system-arch.c`
Tests native OpenMP GPU architecture detection via external helper tools, including failure/empty-output cases, explicit target-mode errors, merged multi-arch discovery, and malformed `CLANG_TOOLCHAIN_PROGRAM_TIMEOUT`. Important knobs are `--offload-arch=native`, `--nvptx-arch-tool`, `--amdgpu-arch-tool`, `--offload-arch-tool`, `-fopenmp-targets=...`, and `-nogpulib`; integration-wise it verifies the driver translates helper output into target-specific `-target-cpu` selections for NVPTX/AMDGPU jobs. Risk is environment sensitivity and helper-script contract drift; study notes should include that this file documents both generic “cannot determine openmp architecture” and target-specific guidance strings.
