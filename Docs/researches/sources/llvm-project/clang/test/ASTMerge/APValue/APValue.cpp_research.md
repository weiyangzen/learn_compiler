# Research: sources/llvm-project/clang/test/ASTMerge/APValue/APValue.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/APValue/APValue.cpp`
AST-merge stress test for constant evaluation payloads (`APValue`) across many kinds: integers, `__uint128_t`, floats, structs, bases, vectors, arrays, unions, member pointers, lvalues, `type_info`, and string literals. It is currently `XFAIL`, which signals that merged constant-value serialization/import is incomplete; still, the file documents the expected dumped shapes for a wide APValue matrix.
