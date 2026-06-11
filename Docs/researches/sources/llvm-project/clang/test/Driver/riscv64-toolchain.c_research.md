# Research: sources/llvm-project/clang/test/Driver/riscv64-toolchain.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv64-toolchain.c`
- Purpose: broad riscv64 end-to-end toolchain and ABI regression suite.
- Important configuration: GCC/basic tree discovery, multilib Linux/ELF layouts, compiler-rt vs libgcc selection, resource-dir include policy, `--no-relax`, static PIE linker flags, and extensive LP64 alignment/size/calling-convention IR checks.
- Dependencies: multiple input SDK trees, `FileCheck`, emitted LLVM IR, isolated `PATH`.
- Integration role: 64-bit analog of the riscv32 toolchain contract, covering both driver/linker behavior and language ABI exposure.
- Risks: large and cross-cutting; it mixes toolchain search, linker semantics, and target ABI details.
- Study note: the type ABI checks differ materially from riscv32, especially `long`, pointers, `va_list`, and sign/zero extension behavior.
