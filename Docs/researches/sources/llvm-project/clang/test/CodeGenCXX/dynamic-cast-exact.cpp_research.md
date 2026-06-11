# Research: sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-exact.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-exact.cpp`

- Purpose: checks the positive side of exact `dynamic_cast` optimization: replacing `__dynamic_cast` with direct vptr/vtable comparisons and offset-to-top arithmetic when safe.
- Important symbols/config: `B final : Offset, A`, large multiple/virtual-inheritance hierarchy `H`, invalid private-base case `H1`, and regression namespaces `GH137518`/`GH64088`.
- Dependencies/integration: covers exact-pointer cast lowering, reference bad-cast paths, multiple-inheritance top adjustment, vtable usage marking, and unreachable/null simplification.
- Risks/study notes: study the contrast between `exact_single`, `exact_multi`, and invalid/private-base cases. The vtable-use regression (`GH64088`) matters because optimized code may still force emission of RTTI/vtable artifacts.
