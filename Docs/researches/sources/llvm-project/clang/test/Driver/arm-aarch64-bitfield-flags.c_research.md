# Research: sources/llvm-project/clang/test/Driver/arm-aarch64-bitfield-flags.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arm-aarch64-bitfield-flags.c`
Purpose: checks Arm-only acceptance/forwarding of `-faapcs-bitfield-width`, `-fno-aapcs-bitfield-width`, and `-faapcs-bitfield-load`, while AArch64 invocations are expected to fail. Integration role: option-gating test across related targets. Study note: the “not %clang ... | FileCheck” pattern on AArch64 means the interest is in the absence/presence of flags in the failing command output, not success.
