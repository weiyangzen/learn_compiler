# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-popcnt.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-popcnt.c`
- Purpose: covers parity, popcount, count-leading-zeros, and count-trailing-zeros XL helpers.
- Important symbols: `__builtin_ppc_poppar4/8`, `__cntlz4/8`, `__cnttz4/8`, `__popcnt4/8`.
- Dependencies/config: 32/64-bit Linux/AIX; external `ui` and `ull`.
- Integration role: confirms these helpers are expressed via generic LLVM bit-count intrinsics and small post-processing (`and 1`, truncation).
- Risks/study notes: parity helpers are not dedicated intrinsics here; they are synthesized from `ctpop` and masking.
