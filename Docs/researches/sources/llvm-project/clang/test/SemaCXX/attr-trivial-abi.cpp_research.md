# Research: sources/llvm-project/clang/test/SemaCXX/attr-trivial-abi.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-trivial-abi.cpp`
Purpose: test `trivial_abi` acceptance/rejection on classes across Itanium, Windows, and PS4, with cases for polymorphism, virtual bases, non-trivial fields, deleted copy/move constructors, and templates. Integration role is ABI classification, and the file also compares deprecated `__is_trivially_relocatable` with `__builtin_is_cpp_trivially_relocatable`, highlighting platform differences.
