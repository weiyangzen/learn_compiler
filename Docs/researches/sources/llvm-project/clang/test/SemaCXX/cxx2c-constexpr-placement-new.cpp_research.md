# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-constexpr-placement-new.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-constexpr-placement-new.cpp`
- Purpose: tests constant-evaluation rules for placement `new` in C++2c, including storage type preservation, indeterminate pointers, deallocation tracking, and const/mutable object mutation.
- Important symbols: global placement `operator new/new[]`; `ok`, `conversion`, `indeterminate`, `array1`, `array2`, `alloc`, `alloc_err`; `S` with heap-owning constexpr ctor/dtor.
- Dependencies/configuration: C++2c with and without the experimental constant interpreter.
- Integration role: validates Sema/constant-evaluator checks for placement new on existing storage during constexpr/consteval execution.
- Risks/study notes: high-value cases are “placement new would change type of storage”, missing deallocation after live heap allocation, and modifying const-qualified storage via placement new.
