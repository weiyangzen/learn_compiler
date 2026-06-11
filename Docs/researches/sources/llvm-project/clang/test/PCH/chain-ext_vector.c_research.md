# Research: sources/llvm-project/clang/test/PCH/chain-ext_vector.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-ext_vector.c`
Purpose: consumer for chained ext-vector type fixtures, checking swizzle typing. Important symbol is `int test(float4 f4) { return f4.xy; }` with expected type error mentioning `float2`. Dependencies/integration: ext-vector type identities across chained PCH layers. Risk/study note: tiny but useful because swizzle expressions embed resulting vector type.
