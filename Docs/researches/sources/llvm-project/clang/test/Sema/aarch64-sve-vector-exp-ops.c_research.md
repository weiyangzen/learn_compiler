# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-vector-exp-ops.c

Source group: `group-006045-dde132916c0c`
Grouped report: `Docs/researches/groups/group-006045-dde132916c0c_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-exp-ops.c`

- Purpose: verifies that `__builtin_elementwise_exp` and `__builtin_elementwise_exp2` reject an SVE vector argument.
- Important symbols: `test_exp_vv_i8mf8`, `test_exp2_vv_i8mf8`, each taking `svfloat32_t` and returning the builtin call result.
- Configuration: `clang_cc1 -triple aarch64 -target-feature +sve -disable-O0-optnone -o - -fsyntax-only -verify`; still sema-only.
- Visible rule being locked in: Clang diagnoses SVE `svfloat32_t` as invalid for these elementwise math builtins with “1st argument must be a scalar or vector of floating-point types”.
- Dependencies/integration: relies on `<arm_sve.h>` typedefs and the builtin frontend checker, not on SVE intrinsics.
- Risks/study notes:
  - The diagnostic text is slightly surprising because `svfloat32_t` is visibly floating-point; the test therefore documents a frontend distinction between SVE vectors and the builtin’s accepted vector model.
  - Function suffix `i8mf8` does not match the visible `svfloat32_t` parameter, so naming appears inconsistent.
