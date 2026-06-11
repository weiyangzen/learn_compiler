# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_linear_messages.cpp

Source group: `group-005904-69dfa5f98e2d`
Grouped report: `Docs/researches/groups/group-005904-69dfa5f98e2d_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_linear_messages.cpp`
- Purpose: diagnostic coverage for the `linear` clause, including legacy modifier syntax and OpenMP 5.2 syntax changes guarded by `OMP52`.
- Core fixtures include `xxx`, `test_linear_colons`, `test_template`, `test_warn`, `foomain`, `linear_modifiers`, and supporting globals/types such as `B`, `X::x`, `threadprivate(h)`, and incomplete `S1`.
- The file checks parsing of colon-heavy syntax, modifier forms (`val`, `uval`, `ref`), step expressions, duplicate linear variables, integral/pointer type requirements, threadprivate exclusions, uninitialized step warnings, and zero-step warnings.
- A major integration role is versioned diagnostics: the same source asserts older syntax acceptance/deprecation behavior and newer OpenMP 5.2 “new syntax” requirements. That makes it a compatibility test, not just a pure error test.
- Dependencies include `-verify=expected,omp52`, allocator spelling for warning coverage, and template instantiation to ensure diagnostics survive substitution contexts.
- Risk: this file is especially parser-fragile because `linear` syntax overloads `:` for both scope resolution and clause structure. Study note: read `test_linear_colons()` first for parser ambiguities, then `foomain()`/`main()` for semantic rules, then the `OMP52` branches for migration behavior.
