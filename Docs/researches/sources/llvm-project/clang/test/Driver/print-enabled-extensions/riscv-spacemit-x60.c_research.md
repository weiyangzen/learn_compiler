# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-x60.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-x60.c`
Purpose: validates a smaller SpacemiT `rv64` vector CPU profile. Important checks are the absence of some richer crypto/vendor pieces found in `x100`, while retaining `v`, `zve*`, `zvfh*`, `zvkt`, several supervisor VM features, and `xsmtvdot`. Integration role: mid-range vendor preset coverage. Risk/study note: comparing this file to `x100` is a good study path for understanding which privilege and crypto features are optional.
