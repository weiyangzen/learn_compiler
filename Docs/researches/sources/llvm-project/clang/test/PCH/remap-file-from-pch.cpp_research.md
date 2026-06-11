# Research: sources/llvm-project/clang/test/PCH/remap-file-from-pch.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/remap-file-from-pch.cpp`
Purpose: validates diagnostics when a file that contributed to a PCH is later overridden via `-remap-file`. The source expects a note that `remap-file-from-pch.cpp.h` from the precompiled header has been overridden, and then `zool` should still be undeclared because the remap cannot retroactively alter the PCH content. Risk is silently mixing remapped text with stale serialized AST state.
