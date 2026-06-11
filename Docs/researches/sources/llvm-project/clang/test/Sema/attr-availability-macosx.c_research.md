# Research: sources/llvm-project/clang/test/Sema/attr-availability-macosx.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-macosx.c`
Purpose: baseline macOS availability suite covering strict introduced errors, unavailability, enum/type usage, redeclarations, and partial availability on types. Important symbols are `f0`..`f6`, `not_yet_introduced_struct`, `uses_not_introduced_struct`, `type_info`, and `test/test2`. Dependencies are macOS 10.5 deployment target and feature macro `attribute_availability_with_strict`. Integration role: core contract for macOS availability diagnostics across functions, enums, and tagged types. Risks/study notes: note attachment location on the declaration that actually owns the attr is explicitly tested.
