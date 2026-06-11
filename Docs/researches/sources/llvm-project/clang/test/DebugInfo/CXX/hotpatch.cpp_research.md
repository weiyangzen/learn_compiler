# Research: sources/llvm-project/clang/test/DebugInfo/CXX/hotpatch.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/hotpatch.cpp`
Purpose: verifies `/hotpatch` on x86_64 Windows both marks CodeView symbols as hotpatchable and forwards `-functionpadmin` to the linker. Key symbol is `main`; integration spans frontend, linker driver, and debug symbol flags.
