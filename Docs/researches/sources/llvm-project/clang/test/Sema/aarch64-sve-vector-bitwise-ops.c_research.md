# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-vector-bitwise-ops.c

Source group: `group-006045-dde132916c0c`
Grouped report: `Docs/researches/groups/group-006045-dde132916c0c_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-bitwise-ops.c`

- Purpose: negative sema coverage for AArch64 SVE bitwise operators `&`, `|`, `^`, and unary `~`.
- Important symbols: helper functions `and`, `or`, `xor`, `not`; SVE typedefs from `<arm_sve.h>` including signed/unsigned integer vectors, floating vectors, and `svbool_t`.
- Configuration: `// RUN: %clang_cc1 -verify -triple aarch64-none-linux-gnu -target-feature +sve -fsyntax-only %s` with `// REQUIRES: aarch64-registered-target`; this is diagnostic-only, not codegen.
- Visible rules being locked in:
  - Mixed lane-width vector operands are rejected with “do not have the same number of elements”.
  - Integer/`svbool_t` mixing is rejected; for 8-bit vectors the diagnostic emphasizes truncating implicit conversion.
  - Any bitwise op involving floating SVE vectors is rejected as invalid.
  - Unary `~` is rejected for floating vectors.
- Integration role: regression guard for Clang SVE vector type-checking and diagnostic wording in `-verify` tests.
- Risks/study notes:
  - The file is exhaustive but repetitive, so it is brittle against diagnostic wording changes.
  - `not` declares `svfloat32_t f64` rather than `svfloat64_t f64`; the test still checks rejection, but the name/type mismatch reduces clarity.
