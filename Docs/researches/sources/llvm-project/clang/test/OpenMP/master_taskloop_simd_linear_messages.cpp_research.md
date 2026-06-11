# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_linear_messages.cpp

Source group: `group-005881-b38a8dcba1bc`
Grouped report: `Docs/researches/groups/group-005881-b38a8dcba1bc_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_linear_messages.cpp`
- Purpose: parser and Sema coverage for `linear(...)` on `master taskloop simd`, including old modifier syntax, OpenMP 5.2 syntax updates, step expressions, and type rules.
- Important symbols: `xxx` checks uninitialized step use; `test_linear_colons()` stresses colon parsing vs `::`; templates `test_template`, `test_warn`, and `foomain` exercise integral/pointer requirements, zero-step warnings, and versioned modifier syntax; `linear_modifiers` isolates `val/uval/ref`.
- Dependencies/configuration: `OMP52` toggles newer `linear(list: [modifier,] step(...))` syntax and associated exclusivity/duplication errors; allocator warnings are also covered.
- Integration role: validates the clause parser, modifier normalization, object-type checks, and the connection between loop semantics and per-iteration linear stepping.
- Risks/study notes: colon-heavy tests are intentionally parser-fragile; this file is the clearest place here to see how Clang handled the 5.2 syntax migration while preserving older diagnostic behavior.
