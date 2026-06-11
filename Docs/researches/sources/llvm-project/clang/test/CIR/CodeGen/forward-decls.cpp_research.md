# Research: sources/llvm-project/clang/test/CIR/CodeGen/forward-decls.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/forward-decls.cpp`
- Purpose: validates CIR record-type materialization for incomplete, later-completed, self-recursive, mutually recursive, and deeply nested anonymous/named record graphs.
- Important symbols: split-file partitions `incomplete_struct`, `mutated_struct`, `recursive_struct`, `indirect_recursive_struct`, `complex_struct`; functions like `testRecursiveStruct` assert member access through completed recursive types.
- Dependencies/integration: uses `split-file`, `%clang_cc1 -fclangir -emit-cir`, and `FileCheck` against CIR type syntax `!cir.record<... incomplete>` and member ops like `cir.get_member`.
- Risks/study notes: recursive-type checks are brittle because they encode large canonicalized type spellings; comments note CIR currently expands indirect recursive types because type aliases in recursive types are not yet supported.
