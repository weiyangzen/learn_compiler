# Research: sources/llvm-project/clang/test/CodeGenCXX/atomicinit.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/atomicinit.cpp`
- Purpose: Verifies initialization of atomic objects uses ordinary stores/constant data, while later assignment uses atomic operations where required.
- Key points: `A::v` stores atomically but `A::A(int)` initializes non-atomically; `__c11_atomic_init` is checked on class and `_Atomic(bool)` objects; `PR18097` compares dynamic global initialization of `_Atomic(X)` with constant-folded static initialization and `memcpy` of constexpr subobjects. Risks/study notes: the key distinction is initialization versus mutation, especially for globals and aggregate `_Atomic` wrappers.
