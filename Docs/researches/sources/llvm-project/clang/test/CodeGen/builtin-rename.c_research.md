# Research: sources/llvm-project/clang/test/CodeGen/builtin-rename.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-rename.c`
Simple name-collision test where user-declared `printf` shadows builtin knowledge. The integration role is symbol-table hygiene: Clang must emit one declaration for `printf` and treat `(const char*)printf` as the user symbol, not duplicate or rename via builtin machinery.
