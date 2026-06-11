# Research: sources/llvm-project/clang/test/Driver/eval-method-with-unsafe-math.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/eval-method-with-unsafe-math.c`
Purpose: negative tests for incompatible use of strict FP eval method with unsafe-math knobs like `fapprox-func`, `mreassociate`, and `freciprocal-math`. Role: frontend option conflict diagnostics. Risk: strict-FP mode must reject optimization flags consistently.
