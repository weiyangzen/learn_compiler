# Research: sources/llvm-project/clang/test/SemaOpenACC/cache-construct.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/cache-construct.cpp`
Purpose: semantic checks for valid `cache` operands. Valid cases are array elements/sections on local, member, and template arrays; invalid cases are whole arrays and scalars. Integration role: ensures Sema rejects non-subarray/non-element operands with a specific diagnostic. Risk/study note: this is intentionally narrow and complements the AST file rather than clause-location warnings.
