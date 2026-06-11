# Research: sources/llvm-project/clang/test/Driver/riscv-march-mcpu-mtune.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-march-mcpu-mtune.c`
- Purpose: focused precedence test for `-march`, `-mcpu`, and `-mtune`.
- Important configuration: shows default generic CPU, `-mtune` affecting only tuning, `-march` overriding arch features, `-mcpu` supplying both arch+tuning defaults unless superseded by `-mtune`.
- Dependencies: `FileCheck` on `-###` output.
- Integration role: documents the policy layering among the three most important RISC-V target selectors.
- Risks: easy place for precedence regressions when CPU databases or default-resolution logic change.
- Study note: complements the larger `riscv-cpus.c` by isolating precedence rather than enumerating CPU contents.
