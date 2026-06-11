# Research: sources/llvm-project/clang/test/Sema/attr-capabilities.cpp

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-capabilities.cpp`
Purpose: C++ coverage for capability expressions involving `this` and overloaded `operator!`. `Mutex` is a valid `shared_capability("mutex")` class, while `NotACapability` shows how `this` and `!this` are diagnosed when the receiver type is not annotated. Integration role: complements the C test by exercising member-function parsing and C++ operator semantics in thread-safety attributes. Risk/study note: `!this` can type-check either as capability-like via overload or as `bool`, so diagnostics depend on actual annotated type.
