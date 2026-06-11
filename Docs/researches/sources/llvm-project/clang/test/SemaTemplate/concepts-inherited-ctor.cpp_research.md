# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-inherited-ctor.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-inherited-ctor.cpp`
Regression file for inherited constructors when the base constructor is constrained. `GH62361::B<void>` inherits from `B<int>` and should remain constructible, while `B<char>` should fail all initialization forms; `no_early_substitution` and `GH62362` ensure constraint substitution for inherited constructors occurs in a SFINAE/satisfaction context, not eagerly. Integration role is inherited-constructor candidate synthesis under concepts.
