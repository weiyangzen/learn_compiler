# Research: sources/llvm-project/clang/test/SemaTemplate/ms-unqualified-base-class.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ms-unqualified-base-class.cpp`
Tests Microsoft-extension acceptance of unqualified base-class constructor initializers in class templates, and contrasts it with conforming C++20 rejection. `Derived() : Base() {}`, `AggregateDerived(T) : AggregateBase{4}`, `Vec`-based examples, and conforming `ConformingBase<T>` show both extension and standard forms; dependencies are version-specific verify prefixes and optional delayed parsing. Integration role is compatibility plus transition behavior as standards tighten the rule.
