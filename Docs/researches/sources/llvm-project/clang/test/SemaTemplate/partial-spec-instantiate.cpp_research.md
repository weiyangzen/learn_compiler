# Research: sources/llvm-project/clang/test/SemaTemplate/partial-spec-instantiate.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/partial-spec-instantiate.cpp`
Regression suite for instantiating partial specializations and ensuring the correct specialization context is used. It covers `X2<U*>` calling specialized `X<char>::g`, inherited members through partial specializations, narrowing of bool NTTPs, implicit constructor instantiation through wrapper/container conversion, alias-template-based specialization selection, and nested member template partial specialization in `GH60778`. Integration role is instantiation correctness after specialization matching; risk is wrong template-argument mapping between primary and specialization.
