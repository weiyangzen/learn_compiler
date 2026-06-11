# Research: sources/llvm-project/clang/test/Sema/warn-unreachable-file-scope.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unreachable-file-scope.c`
Checks compile-time evaluation warnings arising in dead or live branches of file-scope and local initializers. Cases include narrowing through constant-condition ternaries, invalid shifts in chosen branches, and comma-operator side effects. Integration role is constant-folding plus reachability in initializers, not statement-level CFG unreachable analysis.
