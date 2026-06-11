# Research: sources/llvm-project/llvm/include/llvm/Support/Alignment.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Alignment.h`
Defines LLVM’s typed alignment model: `Align` for guaranteed power-of-two nonzero alignments and `MaybeAlign` for optional alignments, plus helpers like `alignTo`, `alignAddr`, `commonAlignment`, and compact encode/decode routines. It depends on `MathExtras`, `optional`, and debug-only string helpers; this header is foundational for allocators, binary readers, and layout code that must preserve invariants. Main risks are silent misuse of raw integers, overflow assumptions around `alignAddr`, and the deliberately deleted relational operators involving `MaybeAlign`.
