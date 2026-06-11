# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-dtor-lookup.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-dtor-lookup.cpp`
- `Purpose / integration`: Cross-ABI test contrasting Itanium vs MSVC behavior for destructor-triggered `operator delete` lookup, aggregate argument destruction, and access control.
- `Key points`: `Test1` only errors under MS ABI when `VC`’s vtable usage forces ambiguous delete lookup; later namespaces cover implicit dtors for by-value params, friend-access differences, incomplete types, and lookup context for protected `operator delete`. It maps where MS ABI requires earlier/larger semantic commitments.
