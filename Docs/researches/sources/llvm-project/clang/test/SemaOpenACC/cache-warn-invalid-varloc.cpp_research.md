# Research: sources/llvm-project/clang/test/SemaOpenACC/cache-warn-invalid-varloc.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/cache-warn-invalid-varloc.cpp`
Purpose: warning-only test for `cache` variables declared in the wrong scope relative to an associated `loop`. It covers a top-level directive with no outer loop, an array declared inside the loop body, and a template instantiation case. Integration role: validates the “directive has no effect” warning rather than hard errors. Risk/study note: diagnostic count `2` per pragma matters because both listed cache operands should warn independently.
