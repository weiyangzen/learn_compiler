# Research: sources/llvm-project/clang/test/Driver/ohos.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/ohos.cpp`
- Purpose: C++ companion to the OHOS suite, focusing on C++ runtime linking and multilib behavior.
- Important configuration: checks `-lc++`, `-lm`, `-lc`, static-libstdc++ handling, fully static link adding `-lc++abi` and `-lunwind`, rejection of `-stdlib=libstdc++`, and the same ARM multilib directory selection as the C test.
- Dependencies/integration: shares the OHOS synthetic tree and multilib layout assumptions.
- Risks/study notes: complements `ohos.c`; use both for complete runtime/link behavior.
