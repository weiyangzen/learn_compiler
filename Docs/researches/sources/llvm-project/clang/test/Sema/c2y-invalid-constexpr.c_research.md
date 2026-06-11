# Research: sources/llvm-project/clang/test/Sema/c2y-invalid-constexpr.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2y-invalid-constexpr.c`
Purpose: crash/regression test for invalid C23/C2y `constexpr` usage around an incomplete self-referential struct with a constructor-like token. It expects parser/type errors inside the struct and then a non-constant `constexpr` variable error. Integration role: robust failure handling for incomplete/invalid types in constant-evaluation paths. Study note: the point is graceful diagnostics, not meaningful constexpr semantics.
