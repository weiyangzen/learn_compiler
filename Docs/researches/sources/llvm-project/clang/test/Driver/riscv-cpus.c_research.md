# Research: sources/llvm-project/clang/test/Driver/riscv-cpus.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-cpus.c`
- Purpose: validates `-mcpu` and `-mtune` mapping for a wide range of RISC-V CPUs/vendors.
- Important configuration: checks emitted `-target-cpu`, `-tune-cpu`, large feature bundles, ABI defaults, alias resolution (`generic`, `rocket`, `native`), and failure on unsupported/mismatched CPUs.
- Dependencies: `FileCheck` on `-###` output; some comments defer full extension lists to other tests.
- Integration role: encodes the CPU database contract exposed by the driver, including default ISA/ABI feature selection.
- Risks: high churn area as new CPUs/extensions are added; exact feature bundles are long and brittle.
- Study note: distinguishes clearly between architectural effect (`-mcpu`) and scheduling-only effect (`-mtune`).
