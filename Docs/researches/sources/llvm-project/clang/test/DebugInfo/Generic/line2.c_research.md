# Research: sources/llvm-project/clang/test/DebugInfo/Generic/line2.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/line2.c`
Purpose: ensures no stray branch debug location is attached after the `else` arm’s `bar()+2` sequence. Key symbol is `foo` with the `else` block. Integration is CFG edge location suppression for structured control flow; risk is extra stepping points on synthetic branches.
