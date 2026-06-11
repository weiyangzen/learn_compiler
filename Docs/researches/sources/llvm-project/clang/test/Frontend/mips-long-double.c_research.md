# Research: sources/llvm-project/clang/test/Frontend/mips-long-double.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/mips-long-double.c`
Purpose: verifies `sizeof(long double)` and alignment on MIPS/MIPS64 across FreeBSD/Linux and `_ABI64` splits. Integration is target ABI macro selection; risk is platform-specific ABI drift.
