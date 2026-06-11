# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-darn.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-darn.c`
- Purpose: tests Power9 random-number builtins.
- Important symbols: `testdarn`, `testdarn_raw` under `__PPC64__`, and `testdarn_32` for all modes.
- Dependencies/config: Power9-only; 64-bit checks use `llvm.ppc.darn` and `llvm.ppc.darnraw`, while both 32/64-bit use `llvm.ppc.darn32`.
- Integration role: combines feature gating with width gating; confirms only `darn_32` is usable on 32-bit targets.
- Risks/study notes: the preprocessor gate is part of the test contract here, not just the run lines.
