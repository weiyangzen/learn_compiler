# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-vector-types.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-vector-types.c`
Purpose: validates Clang’s `neon_vector_type` and `neon_polyvector_type` attributes independently of system headers.

Important symbols/configuration: the file defines its own scalar typedefs, including a `USE_LONG` toggle to ensure both `long` and `long long` 64-bit typedef bases are accepted on AArch64. It defines valid vector types, then negative tests for wrong attribute arity, non-integer constant arguments, invalid element types, and invalid total vector sizes.

Dependencies/integration: no `<arm_neon.h>` include; this is a lower-level parser/Sema test for attribute semantics. Multiple RUN lines cover `aarch64`, `arm64`, and `arm64_32`.

Risks/study notes: this file documents the contract of Clang’s builtin vector attributes more directly than ACLE headers do. A key rule is total vector size must be exactly 64 or 128 bits.
