# Research: sources/llvm-project/clang/test/SemaCXX/ptrauth-triviality.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-triviality.cpp`
Trait matrix for how ptrauth-qualified pointers and ptrauth-vtable-pointer attributes affect trivial construction, assignment, copyability, relocatability, and equality comparability. Key macros are `AQ`, `IQ`, `AA`, `IA`, `PA`; key types are `S1`–`S7`, `Holder<T>`, and `MultipleInheriter<Bases...>`. It integrates with ABI-relevant type traits and vtable-pointer authentication rules; study note is that deprecated `__is_trivially_relocatable` and newer `__builtin_is_cpp_trivially_relocatable` are both checked to catch divergence.
