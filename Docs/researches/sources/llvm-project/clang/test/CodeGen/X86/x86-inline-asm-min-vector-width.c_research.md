# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-inline-asm-min-vector-width.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-inline-asm-min-vector-width.c`
Purpose: Infer `min-legal-vector-width` from inline asm vector operands/results. Important symbols/config: custom `__m128i/__m256i/__m512i`, functions `testXMMout/YMMout/ZMMout` and input variants using `"v"` constraints with `vmovdqu/vmovdqu64`. Dependencies/integration: emitted function attributes must track widest asm vector touched: `128/256/512`. Risks/study notes: useful for understanding that inline asm participates in vector-width legalization requirements just like builtins and signatures.
