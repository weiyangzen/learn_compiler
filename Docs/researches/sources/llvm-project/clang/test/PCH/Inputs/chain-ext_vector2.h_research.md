# Research: sources/llvm-project/clang/test/PCH/Inputs/chain-ext_vector2.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/chain-ext_vector2.h`
Purpose: second chained-PCH vector fixture. Important symbol is `typedef __attribute__((ext_vector_type(4))) float float4;`. Dependencies/integration: complements `float2` to test swizzle result typing across chained PCH inputs. Risk/study note: small but ABI/tooling relevant because ext-vector layout is target-sensitive.
