# Research: sources/llvm-project/clang/test/Driver/riscv-mcmodel.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-mcmodel.c`
- Purpose: checks accepted RISC-V code models and their mapping into backend `-mcmodel=*`.
- Important configuration: `small/medlow -> small`, `medium/medany -> medium`, `large` allowed only on riscv64 and rejected with PIC.
- Dependencies: `FileCheck` on driver output and diagnostics.
- Integration role: protects code-model validation, which affects code/data addressing ABI assumptions.
- Risks: important correctness boundary; `large` + PIC invalidity is explicitly contractual here.
- Study note: aliases (`medlow`, `medany`) are normalized before reaching cc1.
