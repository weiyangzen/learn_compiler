# Research: sources/llvm-project/clang/test/CodeGen/fpconstrained-cmp-double.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fpconstrained-cmp-double.c`
Purpose: covers constrained versus ordinary compare lowering for `double`, including quiet/signaling forms and builtin comparison helpers. Symbols are `QuietEqual`, `QuietNotEqual`, `SignalingLess*`, `QuietLess*`, `QuietUnordered`, and run modes for `ignore`, `strict`, `maytrap`, and `frounding-math`. Dependencies are constrained compare intrinsics `fcmp`/`fcmps`, metadata encoding of predicates and exception behavior, and builtin lowering. Integration role is semantic accuracy for strict FP comparisons; risk is using quiet when signaling is required or attaching wrong exception metadata.
