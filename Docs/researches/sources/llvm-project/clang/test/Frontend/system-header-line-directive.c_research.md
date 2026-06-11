# Research: sources/llvm-project/clang/test/Frontend/system-header-line-directive.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/system-header-line-directive.c`
Purpose: verifies that `#line` directives within system headers preserve “system header” status for downstream diagnostics and line markers. It also includes a real expected error from `line-directive.h` to prove semantic effect.
