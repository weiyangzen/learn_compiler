# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_proc_bind_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_proc_bind_messages.cpp`
- Purpose: diagnostics for `proc_bind(...)` on `parallel master`, with OpenMP 5.0 vs 5.1 keyword differences.
- Important symbols: only `foo()` and nested `parallel master` regions in `main`.
- Configuration: dual verify prefixes `omp50`/`omp51` capture the accepted enumerators (`primary` added in 5.1).
- Dependencies/integration: tests clause parsing, accepted binding policies, duplicate-clause rejection, and ordinary valid nesting with `master`, `close`, and `spread`.
- Risks: tightly coupled to spec-version keyword tables and exact diagnostic text.
- Study notes: this is the concise versioned contract for `proc_bind` spelling on `parallel master`; the only notable version delta here is `primary`.
