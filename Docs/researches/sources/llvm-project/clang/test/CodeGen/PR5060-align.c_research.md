# Research: sources/llvm-project/clang/test/CodeGen/PR5060-align.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PR5060-align.c`
Purpose: alignment regression for explicit `aligned(16)` on both a static local and a VLA; key symbols are `foo()` returning a `static char p` and `bar(long n)` declaring `char p[n] __attribute__((aligned(16)))`, with IR expected to honor 16-byte alignment; integration role is preserving attribute-driven storage alignment across static and stack allocation paths; risk/study note: it does not inspect actual address arithmetic, only metadata/alignment on allocations.
