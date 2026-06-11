# Research: sources/llvm-project/clang/test/CodeGen/xray-attributes-skip-entry-exit.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-attributes-skip-entry-exit.cpp`
Bundle-specific regression ensuring function-only entry or exit instrumentation adds `"xray-skip-exit"` or `"xray-skip-entry"` respectively. The lone function `justAFunction` isolates attribute synthesis logic.
