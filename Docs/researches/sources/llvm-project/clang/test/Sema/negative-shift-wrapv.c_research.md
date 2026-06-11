# Research: sources/llvm-project/clang/test/Sema/negative-shift-wrapv.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/negative-shift-wrapv.c`
- Purpose: verifies `-fwrapv` suppresses warning for shifting a negative signed constant.
- Key symbols/config: `-Wall -ffreestanding -fwrapv`, `i = -1 << 1;`, `expected-no-diagnostics`.
- Integration/risk/study: narrow warning-policy regression for signed-overflow assumptions.
