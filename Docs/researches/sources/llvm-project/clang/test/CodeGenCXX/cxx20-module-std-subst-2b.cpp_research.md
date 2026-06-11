# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-std-subst-2b.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-std-subst-2b.cpp`
Purpose: checks standard-substitution mangling inside a named module when `std::char_traits` is declared in module scope rather than global module. Important symbols are imported `RenameString`, local `namespace std { char_traits }`, and `f(str<char, std::char_traits<char>>& )`; check expects `Sb`, not `Ss`, substitution. Risk: this is pure ABI mangling policy.
