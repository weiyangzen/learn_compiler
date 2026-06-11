# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_linear_messages.cpp

Source group: `group-005933-4f940ce8a434`
Grouped report: `Docs/researches/groups/group-005933-4f940ce8a434_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_linear_messages.cpp`
- Purpose: diagnostics and warning coverage for `linear(...)`, including OpenMP 5.2 `step(...)` syntax and colon parsing ambiguities with C++ scope resolution.
- Important symbols/config: allocator handles, `xxx` uninitialized warning, namespace/class statics (`X::x`, `B::ib`), template helpers `test_template`, `test_warn`, `foomain`, and many cases for bad list items, non-integral/pointer types, zero step, threadprivate conflicts, and `uval`/`step` modifier rules.
- Dependencies: verify mode with optional `OMP52`, C++ name lookup, OpenMP linear semantics, and allocator diagnostics.
- Integration role: regression coverage for both parser disambiguation (`:` vs `::`) and semantic validation of linear variables/steps on combined target-parallel loops.
- Risks/study notes: this file is dense because it mixes parser, lookup, template-instantiation, and clause-semantics tests; especially useful for studying OpenMP 5.2 linear-clause evolution.
