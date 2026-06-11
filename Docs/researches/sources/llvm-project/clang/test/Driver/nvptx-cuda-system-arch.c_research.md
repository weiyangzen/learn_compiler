# Research: sources/llvm-project/clang/test/Driver/nvptx-cuda-system-arch.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/nvptx-cuda-system-arch.c`
- Purpose: validates CUDA architecture autodetection via external `nvptx-arch` helper.
- Important configuration: failure/empty-output diagnostics for `--offload-arch=native`, successful detection of `sm_70`, `-march=native` on NVPTX target, multiple-GPU warning choosing first architecture, and malformed `CLANG_TOOLCHAIN_PROGRAM_TIMEOUT`.
- Dependencies/integration: depends on copied helper scripts under `%t`; covers both legacy and new offload drivers.
- Risks/study notes: good reference for how “native GPU arch” detection fails and how diagnostics advise explicit `--offload-arch`.
