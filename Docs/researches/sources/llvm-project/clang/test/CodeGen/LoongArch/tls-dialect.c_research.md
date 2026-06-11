# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/tls-dialect.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/tls-dialect.c`
Purpose: tests LoongArch TLS dialect selection at assembly emission time; key symbols/config are global `__thread int x`, `use()`, PIC codegen, and `-enable-tlsdesc` driving `%desc_pc_hi20` versus default `%gd_pc_hi20`; dependencies are target registration and assembly printer relocation syntax; integration role is validating the frontend flag path that toggles TLSDESC usage; risk/study note: it observes relocation mnemonics only, not full TLS access sequences.
