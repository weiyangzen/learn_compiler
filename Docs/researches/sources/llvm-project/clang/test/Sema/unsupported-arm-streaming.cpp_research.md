# Research: sources/llvm-project/clang/test/Sema/unsupported-arm-streaming.cpp

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/unsupported-arm-streaming.cpp`
- Purpose: verifies `__arm_streaming` is rejected on unsupported non-ARM targets.
- Important symbols/configuration: single declaration `void arm_streaming(void) __arm_streaming {}`.
- Dependencies/integration: despite `.cpp`, run as `-x c` on x86_64 Linux.
- Risks/study notes: tiny target-gating test for Arm SME-related attributes.
