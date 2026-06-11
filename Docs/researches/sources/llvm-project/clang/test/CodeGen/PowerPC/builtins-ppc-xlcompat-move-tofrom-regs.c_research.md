# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-move-tofrom-regs.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-move-tofrom-regs.c`
- Purpose: validates special-register move builtins.
- Important symbols: `__mftbu`, `__mfmsr`, `__mtmsr`, `__mfspr`, `__mtspr`.
- Dependencies/config: optimized builds across Linux/AIX; `test_mtmsr` has separate 32-bit check due to width conversion differences.
- Integration role: ties XL-compatible APIs to privileged/special-register LLVM intrinsics with correct width/signature selection.
- Risks/study notes: `mfmsr` returns `unsigned long` but the visible intrinsic in the check is `i32`; ABI widening happens around it.
