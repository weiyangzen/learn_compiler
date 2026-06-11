# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_copyin_messages.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_copyin_messages.cpp`
- Purpose: diagnostic coverage for `copyin(...)` on `parallel for simd`.
- Important symbols: threadprivate globals `h/k/l/m`, namespace threadprivate `A::x` with alias `B::x`, template `ST<T>::s`, and classes `S2`-`S5` model copy-assignment accessibility and threadprivate requirements.
- Configuration: simple `-verify` runs under `-fopenmp` and `-fopenmp-simd`.
- Dependencies/integration: checks OpenMP sema rules that `copyin` items must be threadprivate and copy-assignable, with correct handling of namespaces and aliases.
- Risks: relies on C++ access-control diagnostics and threadprivate bookkeeping matching current wording.
- Study notes: concise example of the distinction between “threadprivate-ness” and ordinary globals/statics; non-threadprivate statics and template statics are explicitly rejected.
