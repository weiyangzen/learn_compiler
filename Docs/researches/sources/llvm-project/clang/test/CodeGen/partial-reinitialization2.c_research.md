# Research: sources/llvm-project/clang/test/CodeGen/partial-reinitialization2.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/partial-reinitialization2.c`
Purpose: tests runtime lowering for partial reinitialization when aggregates are initialized from globals or function returns and then selectively overwritten. Important symbols are `g1`/`g2`/`g3`, wrapper structs/unions (`LP1`, `LP2`, `LP2P2`, `UP2`, `LLP3`), helper functions `get235`, `get456789`, `get123`, and `test1`..`test6`; dependencies are memcpy/memset IR patterns and aggregate return ABI. Integration role: catches miscompiles in staged initialization of locals from copied aggregates; risk is strong coupling to exact memcpy/store sequencing.
