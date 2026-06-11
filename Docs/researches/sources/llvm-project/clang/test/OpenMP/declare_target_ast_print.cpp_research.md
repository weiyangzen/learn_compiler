# Research: sources/llvm-project/clang/test/OpenMP/declare_target_ast_print.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_ast_print.cpp`
- Purpose: AST printer test for `declare target` across OpenMP 5.0/5.1/5.2/6.0 semantics, including `to/enter/local/link`, `device_type`, `indirect`, begin/end forms, templates, namespaces, includes, and nested regions.
- Important symbols/config: version checks via `_OPENMP`, entities like `bar/baz/bazz`, `boo_*`, `zoo/xoo`, locals `l1/l2/l3`, template `C<T>`, `baz<T>`, included `declare_target_include.h`, `foo2`, `x`, `x_local`.
- Dependencies: AST printer, version-gated directive semantics, PCH, C/C++ linkage blocks, included headers.
- Integration role: verifies that source declarations are rewrapped into printed `declare target` regions with the correct normalized clause spelling per OpenMP version.
- Risks/study notes: OpenMP 6.0 `local` is partially supported and explicitly warns for `device_type(nohost)`; nested begin/end regions and included headers are notable edge cases.
