# Research: sources/llvm-project/clang/test/CodeGenCXX/reference-in-block-args.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/reference-in-block-args.cpp`
Checks C++ references passed through Apple blocks, including nested block capture of `ST&` and use inside another block. The integration target is mixed C++/Blocks lowering; risk is incorrect capture mode or lifetime handling for referenced locals across nested closures.
