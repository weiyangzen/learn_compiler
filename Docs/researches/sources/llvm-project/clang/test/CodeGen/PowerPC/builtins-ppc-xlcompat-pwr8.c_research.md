# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr8.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr8.c`
- Purpose: feature-gating test for Power8-only XL-compatible builtins.
- Important symbols: `__icbt`, `__builtin_ppc_icbt`, `__builtin_ppc_stbcx`, `__builtin_vsx_ldrmb`, `__builtin_vsx_strmb`.
- Dependencies/config: positive runs on `-target-cpu pwr8`; negative runs on `pwr7` with `CHECK-NOPWR8`.
- Integration role: verifies both successful lowering and precise diagnostics when `isa-v207-instructions` or Power8 vector support is absent.
- Risks/study notes: this file is more about availability policy than IR detail, except for `stbcx` which checks the exact intrinsic call.
