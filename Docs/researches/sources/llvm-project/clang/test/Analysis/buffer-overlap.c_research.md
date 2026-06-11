# Research: sources/llvm-project/clang/test/Analysis/buffer-overlap.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/buffer-overlap.c`
Purpose: tests overlap detection for `sprintf`/`snprintf` across builtin and checked variants, plus an esoteric no-crash `memcpy` case. Key symbols/config: `BUILTIN`, `VARIANT`, `__sprintf_chk`, `__snprintf_chk`, multiple self-overlap formatting cases, `test_memcpy_esoteric`. Integration role: defines how `alpha.unix.cstring.BufferOverlap` handles formatted output APIs and weird pointer values. Risk/study note: coverage is pattern-driven; unusual aliasing beyond these forms is not addressed.
