# Research: sources/llvm-project/clang/test/OpenMP/scan_inscan_template_nondependent.cpp

Source group: `group-005910-dd26ea4ff95e`
Grouped report: `Docs/researches/groups/group-005910-dd26ea4ff95e_research.md`

## `sources/llvm-project/clang/test/OpenMP/scan_inscan_template_nondependent.cpp`
- Purpose: regression test for a specific template-semantics bug where inscan reductions with non-dependent types inside function templates were rejected.
- Important symbols/configuration: four templates cover `parallel for`, `parallel for simd`, and `simd`, with both `exclusive(sum)` and `inclusive(sum)` forms; `instantiate()` forces `int` instantiation. `expected-no-diagnostics` is the core assertion.
- Dependencies: Clang OpenMP DSA/sema handling in dependent contexts.
- Integration role: protects template instantiation paths where the reduction variable type is fixed (`int`) even though the enclosing function is templated on `T`.
- Risks: narrow test surface; it confirms acceptance only, not AST/codegen behavior.
- Study notes: the file comment explains the bug precisely: DSA-stack population in dependent contexts. The unused template parameter is intentional and central to the regression.
