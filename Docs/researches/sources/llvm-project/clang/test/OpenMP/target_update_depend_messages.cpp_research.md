# Research: sources/llvm-project/clang/test/OpenMP/target_update_depend_messages.cpp

Source group: `group-005978-dac1a9afda69`
Grouped report: `Docs/researches/groups/group-005978-dac1a9afda69_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_update_depend_messages.cpp`
Purpose: parser/sema negative coverage for `depend` on `target update` across OpenMP 4.5, 5.0, and 5.1. Important inputs are the `expected`/`omp4`/`omp5`/`omp51` annotations and malformed forms covering missing parentheses, bad dependency kinds, invalid lvalues, array-section errors, and version-gated diagnostics; dependencies are Clang’s OpenMP parser and semantic checks, not runtime codegen. Integration role: locks diagnostic wording and version-specific acceptance rules for `depend` grammar and operand validity. Study note: many cases deliberately overlap parse recovery and semantic recovery, so small frontend wording/order changes can invalidate many expectations.
