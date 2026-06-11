# Research: sources/llvm-project/clang/test/SemaCXX/overload-resolution-deferred-templates.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overload-resolution-deferred-templates.cpp`
Advanced regression file for deferred instantiation during overload resolution, default arguments, constrained constructors, qualified members, concept failures, initializer-list constructors, pointer-to-member deduction, and several crash cases. Important patterns are `Invalid<T>` defaults, `Movable` self-dependent constraints, `Members<T>`, and `GH62096` / `GH179118`. Integration is delayed template instantiation, constraint satisfaction, and selection of non-template vs template candidates; risks are high because many cases used to instantiate too eagerly or crash.
