# Research: sources/llvm-project/clang/test/OpenMP/declare_target_only_one_side_compilation.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_only_one_side_compilation.cpp`
- Purpose: checks “only emit on one side” behavior for `declare target`/`device_type` variables when host and device triples coincide or differ.
- Important symbols/config: globals `G1..G12` in combinations of `declare variant` nohost, `begin declare target device_type(nohost/host)`, plain declare target, and follow-up `to(...) device_type(...)`; host/device `DAG` checks assert which symbols exist on which side and absence of `ref`, `llvm.used`, `omp_offload`.
- Dependencies/integration: split host/device bitcode flow across PowerPC, i386, and x86_64 triples.
- Risks/study notes: the comment notes mangling oddities/TODOs, so this file documents current behavior more than ideal behavior.
