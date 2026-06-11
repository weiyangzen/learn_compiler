# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-missing-return.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-missing-return.cpp`
Purpose: validates missing-return traps use reason `11` and the corresponding artificial message frame. Key symbol is `missing_return`. Integration is C++/C return sanitizer lowering; risk is epilogue instrumentation placement.
