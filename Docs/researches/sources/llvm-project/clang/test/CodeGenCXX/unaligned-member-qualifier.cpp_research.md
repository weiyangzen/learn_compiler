# Research: sources/llvm-project/clang/test/CodeGenCXX/unaligned-member-qualifier.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/unaligned-member-qualifier.cpp`
This is a mangling/codegen test for `__unaligned` member function qualifiers under MS extensions. Four overload definitions on `A::foo` (``, `const`, `volatile`, `const volatile`) must produce mangled names containing the unaligned qualifier and appropriate calling convention. Integration role is ABI surface correctness.
