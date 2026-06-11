# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_ast_print.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_ast_print.cpp`
- Purpose: C++ AST print/dump/PCH coverage for `adjust_args` and `append_args` clauses on free functions, templates, methods, static methods, and template specializations.
- Important symbols/config: `foo_v1/v2/v3` with `adjust_args(need_device_ptr|need_device_addr|nothing)`, templated `Foo`, `bar1..bar5` with interop append-args permutations, class `A` methods, `templatebar`.
- Dependencies/integration: validates attribute attachment survives PCH and that parameter references inside clauses resolve to the correct `ParmVarDecl`s.
- Risks/study notes: especially relevant for dispatch lowering work; clause order in source is normalized in output, so this file captures canonicalization rules.
