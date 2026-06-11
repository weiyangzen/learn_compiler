# Research: sources/llvm-project/clang/test/Driver/no-integrated-as-win.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/no-integrated-as-win.c`
- Purpose: checks external-assembler availability on Windows-family targets.
- Important configuration: pure Win32 target errors because no external assembler exists; MinGW target allows `-no-integrated-as` and ensures source name is not duplicated in assembler invocation.
- Dependencies/integration: platform-specific assembler tool selection.
- Risks/study notes: subtle command-shape test for MinGW pipeline staging.
