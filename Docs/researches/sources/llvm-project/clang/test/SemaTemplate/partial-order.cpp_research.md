# Research: sources/llvm-project/clang/test/SemaTemplate/partial-order.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/partial-order.cpp`
Exercises partial ordering of class template partial specializations under modern rules, including constraints and class NTTPs. `hana_enable_if_idiom::B`, `GH132562` conversions between structural and scalar NTTPs, and `GH51866::Trait` with ambiguous constrained partial specializations are the key areas; dependency is `-std=c++26`. Integration role is conformance coverage for newer ordering rules and constrained specializations.
