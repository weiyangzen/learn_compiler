# Research: sources/llvm-project/clang/test/Driver/memtag-stack_lto.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/memtag-stack_lto.c`
Purpose: exercises StackSafety with and without MTE, and with no LTO, full LTO, and thin LTO using `llvm-lto2`. It demonstrates that cross-module optimization improves safety knowledge: without MTE there is no relevant report, with MTE and LTO both local and external uses become safe. Integration role: integration test across clang bitcode emission and `llvm-lto2` whole-program analysis. Risk: depends on precise cross-module visibility setup via `-r` symbol resolution arguments.
