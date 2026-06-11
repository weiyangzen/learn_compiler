# Research: sources/llvm-project/clang/test/OpenMP/for_linear_messages.cpp

Source group: `group-005870-ee74b541fdae`
Grouped report: `Docs/researches/groups/group-005870-ee74b541fdae_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_linear_messages.cpp`
- Purpose: diagnostic coverage for `linear` clause parsing and semantic checks, including OpenMP 5.2 syntax updates and deprecations.
- Important symbols/configuration: `xxx` for uninitialized-step warnings, `test_linear_colons()` for `:` vs `::` parsing edge cases, templates `test_template`/`test_warn`, `S1`..`S5`, threadprivate `h` and `C::x`, and `OMP52` branches testing `step(...)`, `val`, duplicate modifiers, and deprecated old syntax.
- Dependencies: Clang parser/Sema for OpenMP clauses, C++ name lookup, template instantiation notes, and verifier prefixes `expected`/`omp52`.
- Integration role: checks admissible linear variables and step expressions, version-gated syntax evolution, interaction with `ordered(1)`, and diagnostics for non-integral/non-pointer types, threadprivate state, incomplete types, and malformed clauses.
- Risks: parser tests around `:` tokenization and OpenMP 5.2 grammar are easy to break during syntax refactors; template-instantiation note locations also make this file fragile.
- Study notes: this file is the semantic counterpart to the codegen test; it is especially useful for understanding how OpenMP 5.2 reshaped `linear` syntax from `linear(modifier(var))` toward `linear(var : modifier, step(...))`.
