# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xcvalu.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xcvalu.c`
- Purpose: builtin-level counterpart for Core-V ALU extension lowering.
- Important symbols/config: direct builtins mirror the C API coverage and add `__builtin_abs`.
- Dependencies: `+xcvalu`; checks again mix generic IR and `llvm.riscv.cv.alu.*` intrinsics.
- Integration role: proves builtin semantics match the public wrapper layer while exposing slightly different front-end cast sequences.
- Risks: builtin vs wrapper lowering can drift subtly; this file is the lower-level ground truth.
- Study notes: unlike the C API file, some sign/zero-extension cases explicitly show truncation back to the narrow type before re-extension, reflecting builtin argument typing.
