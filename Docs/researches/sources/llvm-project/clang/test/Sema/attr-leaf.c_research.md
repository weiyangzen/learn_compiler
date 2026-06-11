# Research: sources/llvm-project/clang/test/Sema/attr-leaf.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-leaf.c`
Purpose: minimal semantic test for `leaf`. Important cases are valid function declaration `f1`, wrong-arity `f2`, wrong-subject variable `var`, and a function definition `f3` where the attribute currently has no effect. Integration role: keeps parser/subject checks stable for an optimization hint attribute. Study note: the FIXME states Clang could warn on definitions in the same TU but currently does not.
