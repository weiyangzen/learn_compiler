# Research: sources/llvm-project/clang/test/OpenMP/interop_messages.cpp

Source group: `group-005875-75276a7bd8a6`
Grouped report: `Docs/researches/groups/group-005875-75276a7bd8a6_research.md`

## `sources/llvm-project/clang/test/OpenMP/interop_messages.cpp`
- Purpose: negative diagnostic coverage for `omp interop` directive validation in C++, missing-definition mode, and C mode.
- Important configuration: three `RUN` modes gated by `WITHDEF`, `WITHOUTDEF`, and `CTEST`; uses `-verify` in C++11 and C99.
- Important symbols: `omp_interop_t`, `foo`, `S`, `T::static_member_func`, `foo2`, plus C-only `bar()` and `struct S`.
- Dependencies: OpenMP interop parser/semantic checks, name lookup, type checking, clause exclusivity checks, and language-mode-specific rules.
- Integration role: exercises malformed interop type lists, missing declarations, wrong operand kinds/types, const rejection for `init`/`destroy`, `prefer_type` item validation, duplicate clauses, `depend` requiring `targetsync`, duplicate use of the same interop variable across action clauses, duplicate `device`/`nowait`, and different acceptance rules for member expressions in C++ vs C.
- Risks: diagnostic text is heavily specified; several tests depend on nuanced “current class member” handling and could shift with parser recovery changes.
- Study notes: this file is the main behavioral spec for what counts as a valid interop variable expression in different language contexts.
