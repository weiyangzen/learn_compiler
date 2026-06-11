# Research: sources/llvm-project/clang/test/SemaCXX/overloaded-operator.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overloaded-operator.cpp`
Large semantic test for overloaded operator use: binary operators, member vs non-member equality, enum restrictions, increment/decrement, dereference, subscript, address-of, comma, call operators, function-pointer conversions, arrow chaining/cycles, ADL, deleted operators, late ADL, template/member-only operators, and C++20 concept-constrained operators. Integration spans most operator-overload resolution paths; risk is broad and includes circular `operator->` detection.
