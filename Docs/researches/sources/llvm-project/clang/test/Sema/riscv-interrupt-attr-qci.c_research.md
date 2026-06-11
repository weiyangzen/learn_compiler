# Research: sources/llvm-project/clang/test/Sema/riscv-interrupt-attr-qci.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-interrupt-attr-qci.c`
Tests RISC-V `interrupt` attribute support for Andes/QCI-style `"qci-nest"` and `"qci-nonest"` modes, including emitted LLVM attributes when `+xqciint` is enabled. Negative coverage checks string-literal requirements, invalid combinations, feature gating, and order dependence with `target("arch=+xqciint")`. This ties front-end validation to backend attribute strings.
