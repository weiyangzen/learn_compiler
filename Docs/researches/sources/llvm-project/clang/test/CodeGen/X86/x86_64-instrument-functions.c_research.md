# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-instrument-functions.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-instrument-functions.c`
Purpose: Verify `-finstrument-functions` and `-finstrument-functions-after-inlining` attach the correct LLVM function attributes. Important symbols/config: `always_inline` `leaf`, caller `root`; checks normal attributes versus `instrument-function-entry-inlined/exit-inlined`. Dependencies/integration: `-disable-llvm-passes` isolates frontend attributes from optimization effects. Risks/study notes: no call insertion is checked here, only attribute tagging.
