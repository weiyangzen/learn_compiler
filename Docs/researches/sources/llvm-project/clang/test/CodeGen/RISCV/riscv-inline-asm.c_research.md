# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-inline-asm.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-inline-asm.c`
- Purpose: broad coverage for RISC-V scalar inline asm constraints, symbolic operands, and modifiers.
- Important symbols/config: constraints `r`, `cr`, `cf`, `R`, `cR`, immediates `I/J/K`, floating register `f`, memory `A`, symbol/address `s` and `S`; modifiers `%i`, `%z`, `%N`.
- Dependencies: uses globals `cf`, `cd`, `f`, `d`, `bf`, `var`, `arr`, `pair`; XLEN-conditional `double_xlen_t`.
- Integration role: exercises frontend parsing and IR lowering of both operand classes and textual operand modifiers across RV32/RV64.
- Risks: large surface but still exact-IR based; modifier rendering is easy to break with assembler-printing refactors.
- Study notes: useful catalog of RISC-V-specific asm constraint letters and their intended operand categories.
