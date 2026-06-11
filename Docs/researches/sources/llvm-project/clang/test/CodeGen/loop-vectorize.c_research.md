# Research: sources/llvm-project/clang/test/CodeGen/loop-vectorize.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/loop-vectorize.c`
Purpose: verifies that `-vectorize-loops` produces vector IR while the default `-O1` path does not. The signal is simple: `for_test()` should contain `fmul <N x double>` with vectorization enabled and scalar `fmul double` otherwise. Integration role: it guards the frontend/new-pass-manager optimization pipeline configuration rather than a specific loop transform algorithm. Risk: because the check is minimal, it is robust, but it only proves some vectorized multiply survived IR emission.
