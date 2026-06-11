# Research: sources/llvm-project/clang/test/CodeGen/builtin-stdc-bit-functions.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-stdc-bit-functions.c`
Broad C23 `<stdbit>`/`__builtin_stdc_*` coverage for leading/trailing zero/one counts, first-bit queries, popcount-based queries, bit width/floor/ceil, `_BitInt`, optional `__int128`, and library spellings. The file mainly validates systematic lowering to `llvm.ctlz/cttz/ctpop` plus the extra control flow/select logic for `bit_floor`/`bit_ceil`; risk is off-by-one or zero-input handling across unusual widths and typed wrapper APIs.
