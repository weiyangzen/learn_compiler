# Research: sources/llvm-project/clang/test/CodeGen/vector-alignment.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vector-alignment.c`
Purpose: checks alignment rules for vector globals across SSE, AVX, and AVX512, including bool ext-vectors and explicit `aligned` overrides. Symbols `v1`-`v12b` cover size-based alignment, target-max capping, and non-power-of-two widths; risk is backend-visible global alignment differing from target ABI expectations.
