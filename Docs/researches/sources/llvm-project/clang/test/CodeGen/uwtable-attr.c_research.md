# Research: sources/llvm-project/clang/test/CodeGen/uwtable-attr.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/uwtable-attr.c`
Purpose: checks how function `uwtable` attrs and module `uwtable` flags respond to unwind-table options in C and C++. Symbol `f` is the visible function, with C++ introducing a destructor path; risk is inconsistent sync/async encoding between function attrs and module flags.
