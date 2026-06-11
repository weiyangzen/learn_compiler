# Research: sources/llvm-project/clang/test/SemaCXX/lookup-through-export.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lookup-through-export.cpp`
- `Purpose / integration`: Module-era lookup test ensuring `using namespace` and nested-name lookup work through `export` declaration blocks.
- `Key points`: Two exported blocks mirror the same structure (`A::B::bar` and `D::E::bar`); functions in sibling namespaces refer to `B::bar` / `E::bar` after `using namespace`. Study note: it targets namespace visibility semantics under module export wrappers.
