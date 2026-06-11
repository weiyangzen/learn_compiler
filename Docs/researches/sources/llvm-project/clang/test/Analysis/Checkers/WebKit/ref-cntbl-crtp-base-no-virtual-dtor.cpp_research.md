# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-crtp-base-no-virtual-dtor.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-crtp-base-no-virtual-dtor.cpp`
Purpose: CRTP/thread-destruction specialization regression tests for `RefCntblBaseVirtualDtor`.  
Key symbols/deps: `ThreadSafeRefCountedBase`, `ThreadSafeRefCounted<T, destructionThread>`, `ensureOnMainThread`, nested lambdas deleting `this`, and `Bad*` variants; integration role is verifying the checker can see through constexpr branches and lambda-wrapped deletes, while still flagging cases where deletion is constructed but never executed.
