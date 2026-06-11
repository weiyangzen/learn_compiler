# Research: sources/llvm-project/clang/test/CodeGen/vector-convert-boolean.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vector-convert-boolean.cpp`
Purpose: verifies conversion from arithmetic ext-vectors to boolean ext-vectors and the ABI form of returning packed `<N x i1>`. Overloaded `foo` for `v1i`, `v8i`, `v16i`, and `v32i` all use `icmp ne` against zero; risk is wrong return packing or byval handling for the source vectors.
