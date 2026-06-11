# Research: sources/llvm-project/clang/test/CodeGenCXX/ctor-empty-nounique.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ctor-empty-nounique.cpp`
Regression for `[[no_unique_address]]` empty members on targets where empty returns are not treated as `void`: constructors must not write a dummy byte into nonexistent storage, and non-empty member ctors must receive the correct subobject address. Key types are `S/Z` and `S2/Z2`; the risk is memory corruption around empty subobjects.
