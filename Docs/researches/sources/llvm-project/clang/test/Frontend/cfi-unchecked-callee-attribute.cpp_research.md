# Research: sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute.cpp`
Purpose: comprehensive C++ coverage for `cfi_unchecked_callee` on functions, refs, member pointers, aliases, lambdas, explicit object members, and bracket syntax. Symbols/config: many typedef/using aliases, templates, lambdas, `MemberFunctionPointer()`. Deps/integration: C++ type system with attribute-qualified function types. Risks/study: this is effectively spec coverage for how the attribute participates in overloads, alias identity, and implicit conversions.
