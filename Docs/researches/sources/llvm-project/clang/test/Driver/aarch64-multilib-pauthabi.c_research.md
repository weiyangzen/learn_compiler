# Research: sources/llvm-project/clang/test/Driver/aarch64-multilib-pauthabi.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-multilib-pauthabi.c`
Purpose: regression test that the `pauthtest` ABI selects the correct multilib include directory under a fake sysroot. Important output is `-internal-externc-isystem .../usr/include/aarch64-linux-pauthtest`. Risk/study: ties ABI spelling directly to multilib path resolution.
