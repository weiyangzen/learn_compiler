# Research: sources/llvm-project/clang/test/OpenMP/target_map_names_attr.cpp

Source group: `group-005929-82f23b7ed465`
Grouped report: `Docs/researches/groups/group-005929-82f23b7ed465_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_names_attr.cpp`
Purpose: regression test for Clang OpenMP C++ attribute syntax (`[[omp::directive(...)]])`, specifically map-name debug metadata and mapper-name plumbing in emitted LLVM IR.

- Key setup: two `RUN:` lines compile for `powerpc64le` host with `powerpc64le-ibm-linux-gnu` offload target, once with `-debug-info-kind=limited` and once without; `DEBUG` checks assert map-name strings exist only in debug-enabled IR, while `CHECK-NOT` ensures they are absent otherwise.
- Important symbols: `S1`, `S2`, `S3`; functions `foo`, `bar`, `baz`, `qux`, `secondMapNameInClause`; global declare-target `double t`; declare-mapper `id: S3 s`.
- Coverage in `foo()`: scalar, array section, pointer, struct member, nested pointer-member chains, multiple `map` clauses, and direction modifiers `to`/`from`. The expected strings encode exact user-facing map names such as `s.ps->ps->s.f[:22]`.
- `bar(int N)` checks implicit captures inside a `target` region, including VLA `A[N]`, array `B`, lambda `fn`, and struct member access, with one debug-only constant array of map-name pointers.
- `baz()` covers target-family directives sharing map-name emission: `target`, `target teams`, `target data`, `target enter/exit data`, and `target update`, including `nowait`.
- `qux()` validates declare-mapper integration: mapper-generated component push receives a mapper-name pointer, and debug IR contains `s.Z[0:64]`.
- Specific regression: `secondMapNameInClause()` guards against a bug where the second variable in `map(to: x, y)` reused the first variable’s name.
- Risks/study notes: this test is brittle by design against debug-string formatting, source location encoding, and mapper IR call shapes; it is valuable when changing OpenMP AST lowering, map-clause name construction, or attribute-based directive parsing.
