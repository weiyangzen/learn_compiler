# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-mmintrin.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-mmintrin.c`
This is the MMX compatibility-header test for `<mmintrin.h>` on PPC8/P9, multiple OSes, and both endiannesses. The `test_*` and `_m_*` alias functions cover arithmetic, comparisons, conversions, logic, multiply, packs, set/set1/setzero, shifts, subtractions, and unpacking, sometimes using scalar fallback IR and sometimes Altivec vector operations depending on CPU level. It integrates x86 MMX APIs onto PPC header emulation, with the main risks being CPU-version split behavior and alias coverage drift.
