# Research: sources/llvm-project/clang/test/AST/explicit-base-class-move-cntr.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/explicit-base-class-move-cntr.cpp`
JSON AST regression for return-by-value initialization of derived objects with explicit versus implicit base constructors. `makeDerived1` and `makeDerived2` lock the exact tree of temporaries, base construction kind, and move/copy selection; this is valuable when touching aggregate/list initialization or base-subobject construction rules.
