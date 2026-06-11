# Research: sources/llvm-project/clang/test/CodeGen/AArch64/mixed-neon-types.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/mixed-neon-types.c`
- Purpose: exhaustive type-compatibility/codegen test for builtin vector types and NEON typedefs across C and C++.
- Important symbols/configuration: alias `typedef __Uint8x16_t X;`; `test`, `testboth`, then a long matrix of identity functions converting between builtin spellings like `__Int8x8_t` and public NEON typedefs like `int8x8_t`, `float16x8_t`, `poly64x2_t`, `bfloat16x8_t`, `mfloat8x16_t`.
- Dependencies: requires `aarch64-registered-target`; includes `<arm_neon.h>` after the first function; run lines enable `+neon` for C and C++.
- Integration role: validates frontend type system and ABI consistency for mixed builtin/public NEON vector types, plus one real intrinsic path via `vaddq_u8`.
- Risks: very large and repetitive, so failures can be noisy; any calling convention, mangling, or type canonicalization change across languages will touch many checks.
- Study notes: most functions are pure identity wrappers, making this file mainly about signature lowering and return-value ABI. `testboth` is the only behavioral check that also confirms the typedef alias works as an intrinsic argument type.
