# Research: sources/llvm-project/clang/test/SemaCXX/rval-references.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/rval-references.cpp`
Core rvalue-reference semantics test: collapsing rules, binding failures, overload resolution between lvalue/rvalue refs, conversion-operator use, exception catches, and return-value behavior for move-only types. Important symbols are `irr`, `ilr_c1/ilr_c2`, `over/over2`, `conv_to_not_int_rvalue`, and `MoveOnly`. Integration role is baseline Sema for C++11 rvalue references; study note is that it also checks return-value copy-elision eligibility by intentionally using deleted copy constructors.
