# Research: sources/llvm-project/clang/test/Modules/DebugInfoSubmoduleImport.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/DebugInfoSubmoduleImport.c`
Validates debug metadata for multiple imported submodules, with and without local submodule visibility. Includes `DebugSubmoduleA.h/B.h`; expected `DIModule` nesting and split-DWARF metadata are key. Risk/study: AIX excluded; LLDB-tuned metadata may be fragile.
