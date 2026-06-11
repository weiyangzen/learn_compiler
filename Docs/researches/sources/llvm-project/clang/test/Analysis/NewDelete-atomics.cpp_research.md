# Research: sources/llvm-project/clang/test/Analysis/NewDelete-atomics.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDelete-atomics.cpp`
Regression test for intrusive-reference-count patterns using atomics. It models `RawObj` with `__c11_atomic_fetch_*`, `StdAtomicObj` with `std::atomic<int>`, and three intrusive smart-pointer variants whose destructors may `delete Ptr` when refcount drops to one; all test cases assert the remaining owner still keeps the pointee alive. Risk/study note: the analyzer must not take the deletion branch too aggressively through atomic/refcount logic.
