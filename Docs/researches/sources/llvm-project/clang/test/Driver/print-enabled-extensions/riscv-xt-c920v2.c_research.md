# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-xt-c920v2.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-xt-c920v2.c`
Purpose: validates a richer T-Head CPU that adds vector-related rows on top of the `c910v2` family. Important additions are `v`, `zve*`, `zvfbfmin`, `zvfbfwma`, `zvfh*`, `zvl*`, and vendor `xtheadvdot`. Integration role: tests coexistence of standard RISC-V vector subsets and T-Head vendor extensions. Risk/study note: this file is useful for spotting whether vector implications stay canonical when vendor extensions are present.
