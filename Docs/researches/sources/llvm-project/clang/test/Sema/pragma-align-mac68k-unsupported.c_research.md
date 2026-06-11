# Research: sources/llvm-project/clang/test/Sema/pragma-align-mac68k-unsupported.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-align-mac68k-unsupported.c`
- Purpose: verifies `#pragma options align=mac68k` is rejected on unsupported targets.
- Key config: x86_64 Darwin and i386 Linux.
- Integration/risk/study: target gating for legacy Apple alignment mode.
