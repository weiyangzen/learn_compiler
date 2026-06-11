# Research: sources/llvm-project/clang/test/CodeGen/attr-mrecip.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-mrecip.c`
Purpose: verifies that `-mrecip=!sqrtf,vec-divf:3,divh` is serialized into the `"reciprocal-estimates"` function attribute. `baz` is just the anchor function. Integration role is driver/IRGen propagation of floating-point approximation policy; risk is mostly string-format churn.
