# Research: sources/llvm-project/clang/test/CodeGen/transparent-union-type.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/transparent-union-type.c`
Purpose: exercises target ABI lowering for transparent unions over signed/unsigned integer, enum, pointer, and `long` members. Symbols `tu_c_t`, `tu_s_t`, `tu_us_t`, `tu_l_t`, `etest_t`, `tu_ptr_t`, and `ftest0`-`ftest6` check ext/sign/zero extension and 32/64-bit width behavior; the risk is per-target calling convention drift.
