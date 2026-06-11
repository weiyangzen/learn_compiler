# Research: sources/llvm-project/clang/test/Analysis/z3/cstring-addrspace.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/z3/cstring-addrspace.c`
- `Purpose:` z3 refutation regression for different pointer widths across address spaces.
- `Key symbols/config:` AMDGPU-specific `DEVICE` pointers live in address space 3 with 32-bit pointer size, while generic pointers are 64-bit; specialized `memcpy` calls then force reachable reports.
- `Dependencies/integration:` Uses `alpha.unix.cstring`, debug inspection, and `crosscheck-with-z3=true`.
- `Risks/study notes:` The bug class is SMT serialization of mixed-width pointers during refutation, not the cstring diagnosis itself.
