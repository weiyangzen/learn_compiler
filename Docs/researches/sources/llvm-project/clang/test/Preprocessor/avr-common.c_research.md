# Research: sources/llvm-project/clang/test/Preprocessor/avr-common.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/avr-common.c`
Purpose: checks AVR-common predefines across normal AVR and `avrtiny` variants. Important symbols/configuration: always `AVR`, `__AVR`, `__AVR__`, `__ELF__`; `__AVR_TINY__` only for tiny targets. Dependencies: cc1 AVR triples/CPUs and FileCheck multi-prefixes. Integration role: stabilizes generic macros used by libc headers regardless of exact MCU. Risks: shared macros are easy to regress while adding new AVR families. Study notes: simple coverage split between “AVR” and “TINY”.
