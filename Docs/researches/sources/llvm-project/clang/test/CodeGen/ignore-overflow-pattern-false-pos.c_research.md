# Research: sources/llvm-project/clang/test/CodeGen/ignore-overflow-pattern-false-pos.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/ignore-overflow-pattern-false-pos.c`
Purpose: negative test for UBSan overflow-pattern suppression, making sure “almost matching” idioms still keep overflow handlers. Symbols are extern globals `a,b,c`, `some`, and functions `close_but_not_quite`, `function_calls`, `not_quite_a_negated_unsigned_const`. Dependencies are signed/unsigned overflow sanitizers and the ignore-pattern matcher. Integration role is preventing overbroad suppression; risk is users losing real diagnostics because heuristics matched too much.
