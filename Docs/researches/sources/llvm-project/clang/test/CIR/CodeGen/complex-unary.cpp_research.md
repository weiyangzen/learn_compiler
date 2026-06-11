# Research: sources/llvm-project/clang/test/CIR/CodeGen/complex-unary.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/complex-unary.cpp`
- Purpose: validates unary complex operations and their canonicalization/lowering: conjugation-like `~`, prefix/postfix `++/--`, unary `+`, unary `-`, and `_Float16 _Complex` promotion behavior.
- Important symbols/config: uses `--mlir-print-ir-before=cir-canonicalize` and `--mlir-print-ir-after=cir-lowering-prepare`; key ops are `cir.not`, `cir.inc`, `cir.dec`, `cir.minus`, then lowered into `cir.complex.real/imag/create`.
- Dependencies: CIR pass pipeline behavior is part of the contract here, not just final LLVM; LLVM checks expect `fneg`, integer `sub 0, x`, and real-part-only increment/decrement.
- Integration role: documents the intended rewrite from whole-complex unary ops into per-component operations before LLVM lowering.
- Risks: highly pass-structure-sensitive; some checks depend on exact decomposition strategy and temporary promotion to `float` for `_Float16 _Complex`.
- Study notes: notable semantic points are that `~a` keeps real and negates imaginary, `++/--` affect only the real component, and `_Float16 _Complex` goes through explicit widen/narrow steps.
