# Research: sources/llvm-project/clang/test/DebugInfo/Generic/2010-08-10-DbgConstant.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-08-10-DbgConstant.c`
Checks a `static const unsigned int` used in code is emitted as a global variable expression with `DW_OP_constu`/`DW_OP_stack_value`. This covers constant-value modeling rather than address-based variable location.
