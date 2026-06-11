# Research: sources/llvm-project/clang/test/CodeGenCXX/code-seg3.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/code-seg3.cpp`
Covers overloaded free functions, overloaded virtual members, member-level overrides on top of class-level `code_seg`, and lambda call operators emitted under active pragmas. Important symbols are overloaded `bar_one`, `Base3::barA/barB`, `Foo::bar3/bar4`, and lambdas inside `bar1`/`bar2`; the risk is per-overload or synthesized-closure emission using the wrong segment.
