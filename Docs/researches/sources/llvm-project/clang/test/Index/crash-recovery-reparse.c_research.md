# Research: sources/llvm-project/clang/test/Index/crash-recovery-reparse.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/crash-recovery-reparse.c`
Purpose: analogous crash-recovery test for translation-unit reparse rather than completion, again with remapped input and preamble-file cleanup. The contract is a graceful “Unable to reparse translation unit” diagnostic under crash-recovery mode.
