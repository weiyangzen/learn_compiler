# Research: sources/llvm-project/clang/test/CodeGen/arm-vector_type-params-returns.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-vector_type-params-returns.c`
Purpose: confirms that AArch64 vector typedefs from SVE and/or NEON headers are first-class parameter and return types in IR. The visible functions are simple identity wrappers over `float16x8_t`, `float32x4_t`, `float64x2_t`, `bfloat16x8_t`, and integer vector types, proving they lower directly to LLVM vector returns/params.

Dependencies/integration: runs under several macro combinations including `SVE_HEADER`, `NEON_HEADER`, and both together, with `+sve/+sve2/+sve2p1`; requires `aarch64-registered-target`. Risk/study note: the purpose is not computation but header/type-system interoperability, especially ensuring mixed header inclusion still yields stable canonical ABI types.
