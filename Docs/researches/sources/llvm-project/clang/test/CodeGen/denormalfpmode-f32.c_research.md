# Research: sources/llvm-project/clang/test/CodeGen/denormalfpmode-f32.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/denormalfpmode-f32.c`
Purpose: exhaustive matrix for `-fdenormal-fp-math` and `-fdenormal-fp-math-f32` attribute emission. Only `main` is emitted, but many RUN lines check combinations of `denormal_fpenv(...)`; integration role is command-line FP environment plumbing, with risk in precedence between global and `float:`-specific modes.
