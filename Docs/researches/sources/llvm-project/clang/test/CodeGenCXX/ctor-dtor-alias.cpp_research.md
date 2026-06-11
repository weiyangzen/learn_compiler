# Research: sources/llvm-project/clang/test/CodeGenCXX/ctor-dtor-alias.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ctor-dtor-alias.cpp`
Extensive constructor/destructor aliasing test across ELF and COFF, including weak ODR comdats, global dtors using base dtors directly, calling-convention mismatches, alias chains, and template dtors. Namespaces `test1`..`test12` plus class `C` cover the cases; the risk is severe linker-visible symbol mismatch if alias/comdat rules or base-dtor substitution change.
