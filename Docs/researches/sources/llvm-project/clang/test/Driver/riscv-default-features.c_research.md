# Research: sources/llvm-project/clang/test/Driver/riscv-default-features.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-default-features.c`
- Purpose: checks default LLVM IR target features for bare-metal RISC-V 32/64.
- Important symbols/configuration: trivial `foo` function; `FileCheck` looks for `+32bit/+64bit,+a,+c,+i,+m,+relax`.
- Dependencies: emitted LLVM IR rather than `-###`.
- Integration role: validates default backend feature strings when no explicit ISA flags are given.
- Risks: target-feature string ordering/formatting changes can break the test.
- Study note: this confirms bare-metal defaults are `imac + relax`, not the fuller Linux defaults seen elsewhere.
