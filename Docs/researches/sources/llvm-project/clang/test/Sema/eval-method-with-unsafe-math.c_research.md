# Research: sources/llvm-project/clang/test/Sema/eval-method-with-unsafe-math.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/eval-method-with-unsafe-math.c`
Driver/pragma interaction test for `#pragma clang fp eval_method` against unsafe FP options like `-freciprocal-math`, `-mreassociate`, and `-fapprox-func`. Functions `f2`-`f4_reciprocal_reassociate` encode the combinations, and `FileCheck` verifies emitted diagnostic text. Integration role is policy enforcement between source pragmas and command-line FP modes; risk is message-string sensitivity.
