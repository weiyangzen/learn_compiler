# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-math.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-math.c`
- Purpose: tests miscellaneous PPC math/control-register builtins, mainly FPSCR mutation and PPC fused/estimate ops.
- Important symbols: `__mtfsb0`, `__mtfsb1`, `__mtfsf`, `__mtfsfi`, `__fmsub/__fmsubs`, `__fnmadd/__fnmadds`, `__fnmsub/__fnmsubs`, `__fre/__fres`.
- Dependencies/config: runs on Linux/AIX, 32/64-bit.
- Integration role: verifies PPC-specific scalar operations lower to the correct `llvm.ppc.*` intrinsics and that integer-to-double adaptation for `mtfsf` is preserved.
- Risks/study notes: unlike many other files, this one keeps stack allocas visible in checks; it is more about exact frontend IR than optimized canonical form.
