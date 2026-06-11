# Research: sources/llvm-project/clang/test/Sema/c2x-nodiscard.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-nodiscard.c`
Purpose: C23 `[[nodiscard]]` behavior on structs, enums, functions, and ignored typedef uses. It verifies warning emission when return values of annotated entities are dropped, optional message strings, no-warning `(void)` suppression, and that applying the attribute to plain variables or typedefs is ineffective/diagnosed as ignored. Integration role: attribute propagation into expression-result warnings. Study note: the typedef section is particularly important because it documents which attribute spellings do and do not attach meaningfully to aliases.
