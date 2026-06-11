# Research: sources/llvm-project/clang/test/CodeGen/static-forward-decl.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/static-forward-decl.c`
Purpose: tests tentative static definition followed by an initialized definition. `j` takes the address of `i` before `i` is defined as `10`, and the final emitted global must reflect the initialized storage. Risk is duplicate global creation or losing the initializer.
