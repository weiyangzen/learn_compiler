# Research: sources/llvm-project/clang/test/CodeGen/RISCV/tls-dialect.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/tls-dialect.c`
Purpose: Verifies RISC-V TLS dialect codegen selection between TLSDESC and traditional TLS GD relocations. Important configuration is `-enable-tlsdesc` versus default PIC compilation; the symbol under test is `__thread int x` read by `use()`. Integration role is backend/MC-facing: it proves `%tlsdesc_hi` appears only with descriptor mode and `%tls_gd_pcrel_hi` otherwise. Risk/study note: this is assembly-pattern coverage only and does not test linker/runtime TLS behavior.
