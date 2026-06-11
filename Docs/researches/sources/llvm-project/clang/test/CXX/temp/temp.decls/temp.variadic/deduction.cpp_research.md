# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/deduction.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/deduction.cpp`
- Purpose: positive variadic-template deduction test for explicit instantiation and for partial-specialization matching with converted non-type pack elements.
- Key symbols: `X<I, Types...>`, `f0(X<sizeof...(Types), Types&...>)`, explicit instantiations with varying explicit template args, and `char_values` / `int_values`. Integration role is pack deduction during explicit instantiation and integral conversion in pack-based partial specialization matching; risk/study: comments note unsupported extension for partially explicit argument lists beyond the deducible prefix.
