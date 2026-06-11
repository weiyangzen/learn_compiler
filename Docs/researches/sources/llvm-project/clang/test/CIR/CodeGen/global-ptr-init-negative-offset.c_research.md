# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-ptr-init-negative-offset.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-ptr-init-negative-offset.c`
- Purpose: validates constant global pointer initializers with negative flat offsets, e.g. `&arr[-1]`.
- Important symbols: incomplete external array `arr[]`, globals `before` and `before_field`.
- Dependencies/integration: CIR uses `#cir.global_view<@arr, [-1 : i32]>`; LLVM uses byte-offset GEPs with negative offsets.
- Risks/study notes: source pattern is UB in standard C, but Clang accepts it as a constant expression; this test locks in codegen support rather than endorsing the construct.
