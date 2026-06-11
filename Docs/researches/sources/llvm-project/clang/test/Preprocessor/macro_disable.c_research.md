# Research: sources/llvm-project/clang/test/Preprocessor/macro_disable.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_disable.c`
Purpose: exercises macro self-disabling and rescan rules from C99 6.10.3.4p2, plus several recursion edge cases. Important symbols include recursive `f`, mutually recursive `A/B/C`, PR1820’s `i/h`, token-pasting family `M_0..M_5`, and `n/l/m`. Integration role: verifies the expansion engine prevents infinite recursion while still rescanning where allowed. Risk/study note: output strings encode the disable-set semantics; this file is a dense reference for preprocessor recursion behavior.
