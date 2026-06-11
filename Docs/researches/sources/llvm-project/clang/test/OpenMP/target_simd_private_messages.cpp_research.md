# Research: sources/llvm-project/clang/test/OpenMP/target_simd_private_messages.cpp

Source group: `group-005942-9f88d4a4b4fb`
Grouped report: `Docs/researches/groups/group-005942-9f88d4a4b4fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_private_messages.cpp`
Purpose: negative semantic test for `#pragma omp target simd private(...)` parsing and diagnostics under both `-fopenmp` and `-fopenmp-simd`. It exercises malformed clause syntax, invalid list items, class/member access corner cases, template instantiation paths, and `allocate(...)` interaction.

Important symbols/configuration:
- `// RUN:` uses `-verify` and `-Wuninitialized` for diagnostic matching.
- Forward-declared `struct S1`, threadprivate globals `h` and `A::x`, and classes `S4`/`S5`/`S6`/`S7` create specific failure modes:
  - incomplete types in `private`
  - inaccessible default constructors for privatization
  - invalid member expressions like `private(s.a)`
  - allocator clause requiring `uses_allocators`
- Templates `foomain`, `S6<T>`, `S7<T>` ensure diagnostics survive instantiation.

Dependencies/integration role:
- Depends on Clang’s OpenMP parser/sema, especially target-simd privatization rules, C++ access control, and threadprivate checks.
- Serves as a regression net for diagnostic wording and note locations in templated and non-templated code.

Risks:
- Highly coupled to exact diagnostics and note phrasing; wording changes will break the test.
- Some coverage mixes parser and sema failures on single lines, which can make failures harder to localize.
- `-Wuninitialized` is enabled but only lightly used here; warning ordering could affect stability.

Study notes:
- Useful cases: references (`private(j)`), static locals (`private(m)` accepted), incomplete externs, class members via `this->a`, and invalid privatization of threadprivate objects.
- The allocator case documents that `omp_thread_mem_alloc` on `target simd` is warned as unspecified and rejected unless declared in `uses_allocators`.
