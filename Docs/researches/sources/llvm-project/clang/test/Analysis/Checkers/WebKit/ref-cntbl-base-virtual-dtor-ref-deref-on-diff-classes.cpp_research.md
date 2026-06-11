# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-base-virtual-dtor-ref-deref-on-diff-classes.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-base-virtual-dtor-ref-deref-on-diff-classes.cpp`
Purpose: `webkit.RefCntblBaseVirtualDtor` test where `ref` and `deref` are split across different classes in the hierarchy.  
Key symbols/deps: `RefCountedBase::ref`, `RefCounted<T>::deref`, `Base : RefCounted<Base>`, `Derived : Base`; study note is that the checker should still infer “ref-countable base” and require a virtual destructor on inherited polymorphic bases.
