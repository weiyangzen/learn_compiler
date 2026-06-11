# Research: sources/llvm-project/clang/test/Driver/openmp-offload-headers.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/openmp-offload-headers.c`
- Purpose: checks automatic injection of OpenMP device wrapper headers for GPU offload compilations.
- Important configuration: device cc1 commands should include `openmp_wrappers` and `__clang_openmp_device_functions.h`; `-nostdinc` or `-nogpuinc` disables this.
- Dependencies/integration: tied to OpenMP GPU device compilation setup.
- Risks/study notes: distinguishes builtin-wrapper injection from normal include search.
