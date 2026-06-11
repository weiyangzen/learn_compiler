# Research: sources/llvm-project/clang/test/DebugInfo/Generic/extern-multi.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-multi.c`
Purpose: checks multiple referenced extern declarations of different kinds in one TU all get emitted once with correct types. Important symbols are `ch`, local extern `sh`, function pointer `foo`, and tests `test/test2`. Integration is mixed declaration tracking; risk is partial pruning or malformed function-pointer type metadata.
