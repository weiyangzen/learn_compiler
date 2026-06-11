# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_copyin_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_copyin_messages.cpp`
- Purpose: diagnostics for `copyin(...)` on `parallel master`.
- Important symbols: classes `S1`-`S5`, template `ST<T>::s`, threadprivate globals `h/k/l/m` and `A::x`, plus `main`.
- Configuration: `-verify`, `-ferror-limit 100`, both OpenMP modes.
- Dependencies/integration: checks clause parsing, requirement that items be `threadprivate`, assignment-operator accessibility for copyin, and rejection of arbitrary expressions or non-threadprivate statics.
- Risks: sensitive to assignment operator note wording and threadprivate classification.
- Study notes: this file isolates the distinction between being a valid variable reference and being eligible for `copyin`; only threadprivate storage qualifies.
