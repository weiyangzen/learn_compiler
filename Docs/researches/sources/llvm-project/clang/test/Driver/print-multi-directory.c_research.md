# Research: sources/llvm-project/clang/test/Driver/print-multi-directory.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-multi-directory.c`
Purpose: tests `-print-multi-directory` multilib selection output. Important configurations cover x86 `i386` vs `-m64` on a synthetic multilib sysroot and Android ARM Thumb selection via NDK-like inputs; expected outputs are `32`, `.`, and `thumb`. Integration role: regression coverage for multilib directory suffix computation. Risk/study note: this is tightly coupled to target parsing and multilib-selection logic.
