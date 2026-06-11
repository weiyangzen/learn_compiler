# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_00.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_00.cpp`
- **Purpose:** Baseline implicit-map codegen test for scalar locals captured by `target`, including a helper call from `B::modify`.
- **Important symbols/configuration:** Enabled under `CK1`; many `RUN:` variants cover 32/64-bit, OpenMP 4.5/5.0, and `-fopenmp-simd`. `implicit_maps_integer` checks that local `i` is implicitly captured as a private target parameter with map type `800`.
- **Dependencies/integration role:** Uses `FileCheck` DAG patterns against `__tgt_target_kernel` argument assembly and the outlined target function parameter type.
- **Risks/study notes:** This file establishes the canonical implicit scalar mapping pattern used by later tests. The notable detail is that the kernel receives the scalar by value, not by reference.
