# Research: sources/llvm-project/clang/test/Index/explicit-constructor.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/explicit-constructor.cpp`
Purpose: type-printing regression for C++20 `explicit(bool)` constructors versus ordinary converting constructors. Risk/study: it ensures only the `explicit`-true forms receive the `(explicit)` tag, which matters for semantic tooling that distinguishes implicit conversion viability.
