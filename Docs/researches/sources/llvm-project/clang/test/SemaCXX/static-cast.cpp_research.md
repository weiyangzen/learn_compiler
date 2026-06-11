# Research: sources/llvm-project/clang/test/SemaCXX/static-cast.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/static-cast.cpp`
Purpose: comprehensive `static_cast` legality matrix for scalars, enums, pointers, references, member pointers, inheritance graphs, and overloaded member function pointers. Important symbols: crafted class lattice `A`..`H`, incomplete `I/J`, conversion types `Co1`..`Co4`, and focused namespaces `pr5261`, `PR6072`. Dependencies/integration: pure semantic test using `-verify`; integrates base-access checking, ambiguity detection, virtual-base restrictions, cv-qualification rules, enum conversions, overload resolution, and template instantiation. Risks/study notes: a core source for Clang’s cast diagnostics; the inheritance graph cases are especially good for studying how the compiler distinguishes “unrelated”, “ambiguous”, “private”, and “via virtual base”.
