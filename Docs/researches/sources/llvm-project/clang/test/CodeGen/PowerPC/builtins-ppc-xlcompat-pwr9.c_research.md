# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr9.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr9.c`
- Purpose: tests non-64-bit-exclusive Power9 builtins.
- Important symbols: `__builtin_ppc_cmprb` and `__extract_exp`.
- Dependencies/config: positive runs on `pwr9`; negative runs on `pwr8`.
- Integration role: validates byte-range compare and exponent extraction lowering to `llvm.ppc.cmprb` and `llvm.ppc.extract.exp`.
- Risks/study notes: `cmprb` is checked twice with different mode constants (`0` and `1`), so the file also guards operand-order/immediate handling.
