# Research: sources/llvm-project/clang/test/Parser/cxx-using-directive.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-using-directive.cpp`
- Purpose: validates `using namespace` placement and namespace-name lookup errors.
- Key items: namespace/class name collisions in `B`, `C`, `D`, invalid global `using namespace !`, block-scope `using namespace B/C`.
- Role / risks / notes: useful for namespace vs class lookup and “did you mean” suggestions.
