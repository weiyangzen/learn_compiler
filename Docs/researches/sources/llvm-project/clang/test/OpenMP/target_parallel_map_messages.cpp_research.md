# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_map_messages.cpp

Source group: `group-005938-5652cec438d4`
Grouped report: `Docs/researches/groups/group-005938-5652cec438d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_map_messages.cpp`
- Purpose: broad diagnostics test for `map(...)` on `target parallel`, spanning OpenMP 4.5, 5.0, 5.1, and 5.2 behavior differences.
- Important symbols/configuration: `RUN:` lines drive the same file under multiple OpenMP versions with distinct verify prefixes (`lt50`, `ge50`, `lt51`, `ge51`, `omp52`); `tmain` and `main` cover scalars, arrays, references, incomplete types, threadprivate variables, array sections, duplicate mappings, and map-type modifiers.
- The file exercises grammar errors, invalid map types, non-addressable expressions, array section bounds errors, duplicate/derived mappings, disallowed `release`/`delete` map types, and modifier syntax like `always, tofrom: x`.
- Dependencies/integration: this is a sema test, not a codegen test. It relies heavily on version-gated diagnostics to encode spec evolution, especially around addressable-lvalue requirements and accepted map-type modifiers.
- Integration role: acts as a compatibility fence for `target parallel` map-clause semantics across OpenMP revisions and for Clang’s non-extension mode (`-fno-openmp-extensions`).
- Risks: versioned expectations make maintenance delicate; a legitimate spec-interpretation change can require edits across several verify prefixes. The test also mixes parser, semantic, and version-policy failures in one file, so failures can be noisy.
- Study notes: the most informative cases are the ones split by `lt50/ge50` and `lt51/ge51`; they show exactly where Clang’s interpretation changed with newer OpenMP versions.
