# Research: sources/llvm-project/clang/test/CodeGen/RISCV/abi-empty-structs.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/abi-empty-structs.c`
Purpose: Extensive ABI test for how RISC-V hard-float flattening treats empty structs/unions in C vs C++.

Important symbols/configuration: `empty`, `s1`–`s12`; runs cover RV32/RV64, C/C++, hard-float ABIs with `f`/`d`. Key distinctions: empty fields ignored for flattening, arrays of empty structs not ignored in C++, zero-length arrays handled differently, empty structs as parameters/returns disappear in C but not C++.

Dependencies: `<stdint.h>`, C/C++ language mode differences, RISC-V psABI rules.

Integration role: Protects subtle ABI classification logic that depends on both target ABI and source language.

Risks: Very high semantic subtlety. The comments explicitly note that some array-of-empty behavior is based on observed g++ behavior, not only explicit psABI text.

Study notes: `s5`/`s6` are the key C-vs-C++ divergence cases; `s9`/`s10`/`s11` show that truly empty structs vanish in C calling convention but still occupy a nominal byte in C++ ABI modeling.
