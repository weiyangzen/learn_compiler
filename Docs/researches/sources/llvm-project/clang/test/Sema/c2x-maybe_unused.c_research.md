# Research: sources/llvm-project/clang/test/Sema/c2x-maybe_unused.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-maybe_unused.c`
Purpose: positive coverage for C23 `[[maybe_unused]]` on structs, fields, enums, enumerators, functions, parameters, typedefs, variables, and labels. It also checks that normal unused-variable/typedef/label warnings are suppressed only where annotated. Integration role: warning-suppression semantics for the new standard attribute. Study note: the label case is a useful reminder that the attribute affects more than declarations.
