# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512-inline-asm-kregisters-basics.c

Source group: `group-005725-845372dd3a65`
Grouped report: `Docs/researches/groups/group-005725-845372dd3a65_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512-inline-asm-kregisters-basics.c`
Purpose: sanity check that inline assembly strings containing AVX-512 mask registers `k0`-`k7` are accepted and preserved through Clang IR emission.

Important symbols/configuration: single function `test_basic_inline_asm_with_k_regs`; `RUN:` uses `-target-cpu skylake-avx512`. `CHECK` lines look for literal `kandw %k1, %k2, %k3`, etc., confirming register-name recognition rather than constraint lowering.

Dependencies/integration role: pure inline-asm parsing/printing test for the frontend. It complements constraint-based tests by covering raw textual register references.

Risks: narrow scope; it does not validate operand constraints, typing, or execution semantics. It is sensitive to asm string formatting changes.

Study notes: this is the minimal baseline for AVX-512 k-register syntax support in AT&T-style inline asm.
