# Research: sources/llvm-project/clang/test/CodeGen/RISCV/__fp16-convert.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/__fp16-convert.c`
Purpose: Checks scalar conversion semantics for `__fp16` on RISC-V.

Important symbols/configuration: Globals `y` and `z`; `bar1` converts `__fp16 -> short`, `bar2` converts `short -> __fp16`.

Dependencies: `__fp16` semantics in Clang; on RISC-V it is represented as `half` in IR but converted through `float` for arithmetic conversions.

Integration role: Guards the front-end rule that `__fp16` participates via float promotion in scalar conversions.

Risks: Easy to conflate with `_Float16`; this file specifically verifies the `fpext`/`fptrunc` through `float`.

Study notes: Use this alongside `Float16-arith.c` to distinguish storage type from arithmetic promotion rules.
