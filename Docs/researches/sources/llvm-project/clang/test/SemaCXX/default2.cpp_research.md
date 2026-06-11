# Research: sources/llvm-project/clang/test/SemaCXX/default2.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/default2.cpp`
Purpose: expands default-argument coverage to invalid parameter references, `this`/non-static member use, constructor interactions, later-declared defaults, template parameter defaults, and recursive default evaluation. Key symbols are `g/g2`, `C`, `Y::Nested`, `Z/ZZ`, `C2/C3`, `S/T`, and `PR28105`; config distinguishes pre-C++17 from C++17+. Integration role: guards semantic ordering and lookup constraints around defaults; risk is subtle because many failures depend on declaration order and instantiation context.
