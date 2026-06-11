# Research: sources/llvm-project/clang/test/OpenMP/split_loop_styles.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_loop_styles.cpp`
Minimal test that `split` works when the iteration variable is declared outside the `for` header. `outer_iv` uses outer `int i;` and IR is expected to contain `.split.iv`, proving canonical-loop detection handles this style. Dependencies are loop canonicalization rather than pragma parsing. Risk is overly narrow canonical-loop recognition tied to in-header declarations.
