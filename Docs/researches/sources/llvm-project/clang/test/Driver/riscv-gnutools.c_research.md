# Research: sources/llvm-project/clang/test/Driver/riscv-gnutools.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-gnutools.c`
- Purpose: tests propagation of selected `-march`/`-mabi` into GNU assembler invocations under `-fno-integrated-as`.
- Important configuration: default ISA/ABI for ELF vs Linux triples, explicit `rv32g`/`rv64g`, and `-mno-relax` pass-through.
- Dependencies: GCC toolchain input trees, `FileCheck`.
- Integration role: verifies driver consistency between frontend ISA decisions and external GNU tool invocation.
- Risks: depends on exact assembler argv shape and toolchain layout.
- Study note: narrower than toolchain tests; this file focuses on assembler argument propagation, not full linking.
