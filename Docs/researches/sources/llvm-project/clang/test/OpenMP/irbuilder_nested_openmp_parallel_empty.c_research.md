# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_nested_openmp_parallel_empty.c

Source group: `group-005875-75276a7bd8a6`
Grouped report: `Docs/researches/groups/group-005875-75276a7bd8a6_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_nested_openmp_parallel_empty.c`
- Purpose: IRBuilder regression for nested `#pragma omp parallel` regions, including empty bodies and captured outer variables.
- Important configuration: `-fexceptions -fcxx-exceptions`, optional PCH/debug-info run, and broad `ALL`/`IRBUILDER` check prefixes; `expected-no-diagnostics`.
- Important symbols: `nested_parallel_0`, `nested_parallel_1`, `nested_parallel_2`; generated outlined parallel functions referenced by `__kmpc_fork_call`.
- Dependencies: OpenMP parallel outlining, capture packaging into aggregate structs, nested runtime fork calls, and exception-enabled IR generation.
- Integration role: confirms that nested parallel regions are outlined correctly, that captured locals are threaded through helper structs, and that surrounding non-parallel statements remain in the parent function at the right points.
- Risks: outlined helper numbering/naming is compiler-shape dependent; comments note update-script limitations for new helper functions.
- Study notes: `nested_parallel_2` is the main behavioral specimen because it interleaves regular stores with multiple nested parallel regions, exposing control-flow placement around forks.
