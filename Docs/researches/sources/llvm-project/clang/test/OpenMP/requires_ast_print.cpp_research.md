# Research: sources/llvm-project/clang/test/OpenMP/requires_ast_print.cpp

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/requires_ast_print.cpp`
- Purpose: AST-print coverage for several `omp requires` clauses across OpenMP versions.
- Important configuration: tests default mode, OpenMP 99 (`OMP99`) for `reverse_offload`, and OpenMP 60 (`OMP60`) for `self_maps`; all paths also go through PCH.
- Important symbols: `unified_address`, `unified_shared_memory`, `dynamic_allocators`, `atomic_default_mem_order(seq_cst)`, plus version-gated `self_maps` and `reverse_offload`.
- Dependencies: parser/version gating, AST serialization, and pretty-printer.
- Integration role: verifies that the printer emits only directives supported for the active `-fopenmp-version`, and prints them with the expected clause spellings.
- Risks covered: version-gated directives leaking into earlier modes, printer omissions, or mismatched round-trip text after PCH.
- Study notes: useful as a compact inventory of `requires` clauses supported by this test slice and which ones are gated by spec version.
