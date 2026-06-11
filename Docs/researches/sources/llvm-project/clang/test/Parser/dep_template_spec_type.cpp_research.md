# Research: sources/llvm-project/clang/test/Parser/dep_template_spec_type.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/dep_template_spec_type.cpp`
- Purpose: regression test against nondeterministic stack overflow in dependent template type parsing.
- Key details: `Bar` uses nested dependent aliases like `C::template boop<T::p + rbits>` and `C::template bap<...>`, then derives further types from them. `expected-no-diagnostics` shows the parser/semantic path should be stable.
- Integration/risk/study notes: valuable as a parser recursion/instantiation-safety case rather than a behavior test.
