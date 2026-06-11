# Research: sources/llvm-project/clang/test/PCH/Inputs/chain-ext_vector1.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/chain-ext_vector1.h`
Purpose: first chained-PCH fixture for ext-vector types. Important symbol is `typedef __attribute__((ext_vector_type(2))) float float2;`. Dependencies/integration: vector type serialization and later use in swizzle diagnostics. Risk/study note: vector extents participate in type identity, so mismatches are visible quickly.
