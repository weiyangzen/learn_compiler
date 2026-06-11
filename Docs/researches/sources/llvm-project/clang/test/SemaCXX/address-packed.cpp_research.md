# Research: sources/llvm-project/clang/test/SemaCXX/address-packed.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/address-packed.cpp`
Purpose: semantic regression test for `-Waddress-of-packed-member` in C++11, using `__attribute__((packed))` on records, bases, and templates. Important symbols are `Arguable`, `A`, `B`, `S<T>::get`, and the expected-warning / expected-note pairs that distinguish unsafe `int` member addresses from safe `char`, function, and `void*` flows. Integration role is Clang Sema diagnostics around alignment-sensitive member access; study the intentional exemptions (`void*` casts, incomplete-type cast in `S2::e`) because they define the warning boundary and regression risk.
