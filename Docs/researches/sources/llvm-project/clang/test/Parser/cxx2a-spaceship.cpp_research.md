# Research: sources/llvm-project/clang/test/Parser/cxx2a-spaceship.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2a-spaceship.cpp`
- Purpose: parser precedence and attribute-placement tests around `<=>`.
- Key items: templates `X<0..3>`, overloaded `operator<<`, `operator<=>`, `operator<`; `PR41991` friend comparison operators.
- Role / risks / notes: shows precedence pitfalls between overloaded shift and spaceship, plus that attributes on friend `<` declarations are rejected in that position.
