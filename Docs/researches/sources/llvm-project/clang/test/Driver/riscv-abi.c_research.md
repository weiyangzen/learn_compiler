# Research: sources/llvm-project/clang/test/Driver/riscv-abi.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-abi.c`
- Purpose: verifies default and inferred RISC-V target ABI selection across triples, `-march`, `-mabi`, and assembler input.
- Important configuration: checks `ilp32`, `ilp32e`, `ilp32f`, `ilp32d`, `lp64`, `lp64f`, `lp64d`, plus invalid cross-width ABI rejections.
- Dependencies: `FileCheck` on `-target-abi` in `-###` output and on error diagnostics.
- Integration role: defines ABI inference rules that feed assembler, codegen, and linker compatibility.
- Risks: ABI defaults are central and easy to regress when arch parsing or triple defaults change.
- Study note: this file complements `riscv-arch.c`; ABI and ISA selection are tested separately.
