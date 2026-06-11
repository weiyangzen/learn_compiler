# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_teams_ompx_bare_codegen.cpp

Source group: `group-005890-65234c3285d6`
Grouped report: `Docs/researches/groups/group-005890-65234c3285d6_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_teams_ompx_bare_codegen.cpp`

- Purpose: targeted codegen test for `#pragma omp target teams ompx_bare`, checking the “bare” lowering path on NVPTX for a minimal teams region.
- Source shape: template `ftemplate<tx>` initializes local `a`, enters `target teams ompx_bare num_teams(1) thread_limit(32)`, writes `a = 2`, then returns it; `bar` instantiates `ftemplate<char>`.
- Important configuration: one host compile and one NVPTX64 device compile, with `FileCheck` against a single expected IR stream. `expected-no-diagnostics` means only codegen shape matters.
- Important symbols: checks cover device entry `__omp_offloading_*__Z9ftemplateIcET_i_l13` and outlined body `*_omp_outlined`. Notably the entry directly calls the outlined function with `ptr null` for the global thread id slot and does not check for `__kmpc_target_init` or shared-allocation helpers.
- Dependencies: depends on the Clang/OpenMP extension `ompx_bare` and its NVPTX lowering strategy. The template instantiation forces the test to validate ABI handling for a small scalar template type (`char`) passed through widened IR storage (`i64` in the checked signature).
- Integration role: this is a narrow regression guard for a specialized offload path where the runtime wrapper is minimized and the outlined region is effectively invoked directly.
- Risks: especially sensitive to implementation changes in `ompx_bare` lowering, scalar widening conventions for template return/capture values, and whether Clang chooses to preserve or remove the trivial outlined function boundary.
- Study notes: the most informative contrast is with normal target-teams tests: there is no runtime init/deinit sequence here, and the outlined body is almost degenerate, just storing byte value `2` into the captured slot.
