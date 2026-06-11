# Research: sources/llvm-project/clang/test/Layout/ms-x86-vtordisp.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-vtordisp.cpp`
Purpose: comprehensive vtordisp coverage under MS C++14, including aligned virtual bases, virtual bases with/without own vftables, pragma-controlled vtordisp insertion, destructors, and exported abstract classes. Key pieces are `A/C/D`, `CT`, `XC`, namespaces `pragma_test1`..`pragma_test4`, and later `GD`, `HC`, `IB`; checks distinguish when a vtordisp is needed before a virtual base and when a base’s own vftable is enough to avoid one. Integration role: this is one of the main ABI suites for constructor/destructor dispatch support in MS mode; risk is high because vtordisp placement affects both object size and base adjustment during construction.
