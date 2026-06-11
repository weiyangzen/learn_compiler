# Research: sources/llvm-project/clang/test/SemaTemplate/cxx1z-using-declaration.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/cxx1z-using-declaration.cpp`
Purpose: C++17 pack-expansion `using` declaration tests across constructors, operators, conversions, member functions, types, and block scope.

- Configuration: `%clang_cc1 -std=c++1z -verify`.
- Important symbols: templates `Unexpanded`, `A`, `B`, `C`, `fn1`, `fn2`, `lambda1`, and `Overloader`.
- Dependencies: pack expansion in `using` declarations, dependent bases, inherited constructors/operators, and lambda-local templates.
- Integration role: checks both successful pack-expanded `using` and failure modes such as empty packs, ambiguous imported members, and invalid block-scope member using.
- Risks: heavily recovery-sensitive because one bad expansion can suppress follow-on members; ambiguity tests rely on exact imported overload sets.
- Study notes: `p0195r2_example::Overloader` is the positive canonical case; most earlier namespaces are negative tests for expansion failure or ambiguity.
