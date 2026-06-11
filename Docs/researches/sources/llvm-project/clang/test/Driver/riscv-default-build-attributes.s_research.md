# Research: sources/llvm-project/clang/test/Driver/riscv-default-build-attributes.s

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-default-build-attributes.s`
- Purpose: checks default emission control for RISC-V ELF build attributes in assembly mode.
- Important configuration: `-mdefault-build-attributes` enables `-riscv-add-build-attributes`, `-mno-default-build-attributes` disables it, and the option is ignored for C/C++.
- Dependencies: `FileCheck` on driver output.
- Integration role: preserves a subtle distinction between assembly assembly-time metadata emission and C/C++ codegen behavior.
- Risks: easy to regress if assembly and C/C++ paths are unified too aggressively.
- Study note: “ignored for C/C++” is explicitly part of the tested contract.
