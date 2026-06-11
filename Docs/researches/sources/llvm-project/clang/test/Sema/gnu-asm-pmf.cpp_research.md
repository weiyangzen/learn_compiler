# Research: sources/llvm-project/clang/test/Sema/gnu-asm-pmf.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/gnu-asm-pmf.cpp`
Purpose: rejects passing pointer-to-member values through register-constrained GNU inline asm operands, while allowing ordinary aggregates and static-member functions. Important symbols/config: Windows MSVC and Itanium triples, member pointers to operators, virtual member pointers, data members, lambda call operator, and struct `X`; integration role is C++-specific inline-asm operand validation; risk/study note: PMF representation is ABI-dependent, so forbidding register constraints avoids backend misuse.
