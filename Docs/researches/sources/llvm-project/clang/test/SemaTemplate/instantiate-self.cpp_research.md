# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-self.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-self.cpp`
Purpose: regression suite for self-recursive instantiation cycles in classes, constexpr functions, default arguments, default member initializers, nested enum definitions, exception specs, variables, and template defaults. Key symbols are `test1::A::B`, `test4::A::B`, `test5::A::f/g`, `test8::A::n`, `test10::A::f`, `test11::var/X/Y`, `test12::f`, `test13::A::*`, and `test15::variant`; integration is recursion detection, with high risk in stack overflows and poor cycle diagnostics.
