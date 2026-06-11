# Research: sources/llvm-project/clang/test/OpenMP/loop_collapse_2.cpp

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/loop_collapse_2.cpp`
- Purpose: C++ variant of imperfect-nesting collapse diagnostics, including range-for cases.
- Important symbols/config: `fakevector<T>` supplies range iterators; expected errors target body-defined variables (`jb`, `cx`) and range-init dependence on `myvec3`.
- Integration/risk/study notes: useful for checking that the same collapse legality rules apply across classic `for` and range-for lowering; iterator-based nests are an easy regression surface.
