# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/if.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/if.c`
Purpose: regression test for `-gkey-instructions` on `if` lowering in both C and C++ modes. Key checks tie `icmp`/`br`, assignment-in-condition stores, C++17 init-statement locals, and `ret` to specific `atomGroup`/`atomRank` values via `!DILocation`; integration is `clang_cc1 -> LLVM IR -> FileCheck`. Risk/study: numbering differs between C and C++ because the C++ init-statement adds extra atoms, so this test is intentionally brittle against debug-info scheduling changes.
