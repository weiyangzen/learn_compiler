# Research: sources/llvm-project/clang/test/Sema/arm64-inline-asm.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm64-inline-asm.c`
AArch64 inline-asm constraint/modifier validator. It checks `"z"` constraint use with `%0/%x0/%w0`, warns when operand width and modifier mismatch, and rejects clobber conflicts with fixed register variables (`x1`). Study note: this is the 64-bit sibling of the ARM asm constraint tests.
