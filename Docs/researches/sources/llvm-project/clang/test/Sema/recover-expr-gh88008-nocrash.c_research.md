# Research: sources/llvm-project/clang/test/Sema/recover-expr-gh88008-nocrash.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/recover-expr-gh88008-nocrash.c`
Crash-recovery regression for designated initializer expressions referencing an incomplete type member (`t->y`). Purpose is not rich semantics but ensuring Clang emits the incomplete-type error without crashing during recovery.
