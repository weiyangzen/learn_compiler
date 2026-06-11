# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_03.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_03.cpp`
- **Purpose:** Nested parallel/target mapping test showing how an outer host `parallel` capture feeds an inner `target`, which then launches another `parallel`.
- **Important symbols/configuration:** `implicit_maps_nested_integer(int a)` uses `#pragma omp parallel` around `#pragma omp target`, then another `#pragma omp parallel` inside the target region. Checks differ for 64-bit and 32-bit payload widths.
- **Dependencies/integration role:** Exercises both libomp (`__kmpc_fork_call`) and libomptarget (`__tgt_target_kernel`) lowering in one path, plus outlined function chaining.
- **Risks/study notes:** Key study point is the capture mode transition: host parallel captures `i` by reference, but target capture is by value. This file is sensitive to team/thread metadata as well as offload argument shape.
