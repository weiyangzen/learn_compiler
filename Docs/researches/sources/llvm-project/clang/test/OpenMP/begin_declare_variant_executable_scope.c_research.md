# Research: sources/llvm-project/clang/test/OpenMP/begin_declare_variant_executable_scope.c

Source group: `group-005845-d9b635053e8c`
Grouped report: `Docs/researches/groups/group-005845-d9b635053e8c_research.md`

## `sources/llvm-project/clang/test/OpenMP/begin_declare_variant_executable_scope.c`
- Purpose: positive test that `begin declare variant` works in executable scope, not just namespace/file scope.
- Important symbols/config: two declarations of `f` under different vendor matches, then two block-scoped variant ranges inside `main` that call the matching declaration.
- Dependencies: Windows C mode with MS extensions, `-fopenmp` and `-fopenmp-simd`.
- Integration role: validates scope-sensitive elision and name lookup for statements within a variant range.
- Risks: executable-scope support is less common and could regress separately from declaration-scope handling.
- Study notes: demonstrates that range elision applies to ordinary statements as well as declarations.
