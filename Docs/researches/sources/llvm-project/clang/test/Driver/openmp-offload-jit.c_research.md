# Research: sources/llvm-project/clang/test/Driver/openmp-offload-jit.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/openmp-offload-jit.c`
- Purpose: tests `-fopenmp-target-jit` and its enforced LTO-mode pipeline.
- Important configuration: phase graph must use `lto-bc` for device backend and embed bitcode via `clang-linker-wrapper --embed-bitcode`; incompatible with `-fno-offload-lto` and `-foffload-lto=thin`.
- Dependencies/integration: offload phase planning and linker-wrapper mode selection.
- Risks/study notes: JIT mode is modeled as mandatory full offload LTO, even if the user tries to disable or thin it.
