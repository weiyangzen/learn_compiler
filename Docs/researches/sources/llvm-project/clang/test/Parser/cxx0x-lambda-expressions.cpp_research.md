# Research: sources/llvm-project/clang/test/Parser/cxx0x-lambda-expressions.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx0x-lambda-expressions.cpp`
- Purpose: large lambda grammar and recovery suite spanning captures, designator ambiguities, delete-expression interaction, init-captures, attributes, missing parens, and template instantiation.
- Key items: `class C` methods `f`, `designator_or_lambda`, `delete_lambda`, `init_capture`, `attributes`, `missing_parens`; `PR22122`, `PR42778`, `GH63880`.
- Role / risks / notes: central parser test for lambda syntax evolution from C++11 onward. Study capture-list errors, `delete []` vs lambda, and attribute placement around lambda declarators/bodies.
