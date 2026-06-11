# Research: sources/llvm-project/clang/test/DebugInfo/Generic/debug-line-1.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-line-1.c`
Purpose: checks that a `break` in a `switch` still materializes a basic block carrying line info so stepping/counting works. Key symbol is `f` with `switch(x)` and the checked `sw.bb`/`sw.epilog` branch. Integration is CFG formation with debug locations under asserts; risk is optimizer or CFG simplification altering block structure.
