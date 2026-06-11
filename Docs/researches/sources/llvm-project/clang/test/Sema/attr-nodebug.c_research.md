# Research: sources/llvm-project/clang/test/Sema/attr-nodebug.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nodebug.c`
Purpose: checks legal subjects for `nodebug` and rejects argumented forms. The file shows the attribute is valid on variables/functions but not on parameters in this context; integration role is debug-info emission control, and the risk is inconsistent subject classification across declaration kinds.
