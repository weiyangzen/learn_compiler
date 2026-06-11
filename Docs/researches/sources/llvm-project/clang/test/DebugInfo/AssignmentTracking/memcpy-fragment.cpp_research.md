# Research: sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/memcpy-fragment.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/memcpy-fragment.cpp`
Purpose: checks fragment-sized `dbg.assign` metadata for partial `memcpy` writes into structs. Key cases are `fragmentWhole`, `fragmentWholeToPartial`, `fragmentPartialToWhole`; dependencies are forced assignment tracking and `DW_OP_LLVM_fragment` expressions. Study note: this file is specifically about mapping byte ranges of memcpy destinations back to debug fragments.
