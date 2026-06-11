# Research: sources/llvm-project/clang/test/DebugInfo/CXX/hotpatch-aarch64.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/hotpatch-aarch64.cpp`
Purpose: verifies `/hotpatch` is accepted on Windows AArch64 and sets the hotpatchable flag in debug symbols even without explicit `/hotpatch` because the target is always hotpatchable. Key symbol is trivial `main`; integration is driver/object debug-flag propagation.
