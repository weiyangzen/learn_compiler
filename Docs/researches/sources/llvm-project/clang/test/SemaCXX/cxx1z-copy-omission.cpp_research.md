# Research: sources/llvm-project/clang/test/SemaCXX/cxx1z-copy-omission.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-copy-omission.cpp`
Purpose: checks guaranteed copy elision / materialization rules introduced in C++17, especially where deleted copy ctors or deleted dtors should still matter. Important symbols are `Noncopyable`, `Indestructible`, `Incomplete`, conversion wrappers, and expression forms like casts, conditionals, member/base/delegating construction, and `decltype`. Integration role is Sema validation for when prvalues avoid copies versus when xvalues, derived-to-base conversions, incomplete types, or cleanup requirements still force diagnostics; risk is subtle misclassification of materialization sites and temporary lifetime rules.
