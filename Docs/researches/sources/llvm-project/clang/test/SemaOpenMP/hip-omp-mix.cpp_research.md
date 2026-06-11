# Research: sources/llvm-project/clang/test/SemaOpenMP/hip-omp-mix.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenMP/hip-omp-mix.cpp`
Purpose: verifies host C++ accepts OpenMP syntax while HIP mode rejects all OpenMP target directives. Important config: dual `RUN` lines with `verify=host` and `verify=device`; numbered markers `#01`..`#24` pin each rejection site. Dependencies: x86 and AMDGPU registered targets, HIP language mode, OpenMP parser. Integration role: protects the frontend boundary that HIP device compilation does not support OpenMP target offload constructs. Risks: exhaustive directive list means any new supported/unsupported spelling may require synchronized updates. Study notes: `test23` demonstrates non-target OpenMP `teams` remains in host-only code path.
