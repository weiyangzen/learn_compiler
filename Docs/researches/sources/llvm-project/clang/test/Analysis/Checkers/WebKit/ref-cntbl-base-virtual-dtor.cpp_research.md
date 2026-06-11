# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-base-virtual-dtor.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-base-virtual-dtor.cpp`
Purpose: baseline `RefCntblBaseVirtualDtor` coverage for direct inheritance, suppression, templates, and non-refcountable lookalikes.  
Key symbols/deps: `RefCntblBase` with `ref/deref`, `Derived`, `DerivedWithVirtualDtor`, `[[clang::suppress]]`, fake bases with private/protected `ref/deref`; study note is that accessibility and exact pattern matching matter, so unrelated or non-public lookalikes should stay quiet.
