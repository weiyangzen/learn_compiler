# Research: sources/llvm-project/clang/test/AST/loop-recovery.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/loop-recovery.cpp`
Parser recovery test for malformed `while/for/range-for/do/if/switch` conditions. It checks that AST dumping preserves surrounding statement structure and inserts `RecoveryExpr` where supported; study note: comments explicitly mark a few current limitations, so the file doubles as a recovery-behavior TODO list.
