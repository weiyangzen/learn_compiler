# Research: sources/llvm-project/clang/test/CodeGen/volatile-complex.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/volatile-complex.c`
Targeted alignment regression for volatile complex globals, including overaligned `aligned(32)` variants. Key symbols are `cf`, `cd`, `cf32`, `cd32`; integration role is ensuring front-end/IR alignment is correct for base and imag-part accesses, with study value in how only the first component inherits the stronger object alignment.
