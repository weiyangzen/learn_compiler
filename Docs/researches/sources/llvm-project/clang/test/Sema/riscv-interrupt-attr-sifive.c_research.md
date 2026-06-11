# Research: sources/llvm-project/clang/test/Sema/riscv-interrupt-attr-sifive.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-interrupt-attr-sifive.c`
Covers SiFive CLIC-specific interrupt attribute modes requiring `+experimental-xsfmclic`. It checks stack-swap/preemptible combinations, repeat forms, interaction with `"machine"`, emitted IR strings, invalid arity/type combinations, unsupported spellings, and `target("arch=+xsfmclic")` order sensitivity. This is a dense target-attribute composition test.
