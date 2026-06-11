# Research: sources/llvm-project/clang/test/Modules/Inputs/PR20786/random.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR20786/random.h`
Defines `std::mersenne_twister_engine` friend `operator==` and `random_device` containing the engine. Role is requiring a complete type through recursive include chains. Risk/study: friend injection and completeness are the bug surface.
