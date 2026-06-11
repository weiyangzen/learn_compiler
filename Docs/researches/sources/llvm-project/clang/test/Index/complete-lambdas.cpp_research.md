# Research: sources/llvm-project/clang/test/Index/complete-lambdas.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-lambdas.cpp`
Purpose: C++11 lambda-capture completion test for capture lists under both C++ and Objective-C++ parsing. Risk/study: it documents which names are capturable at each cursor position (`local`, `this`, parameters) and that ObjC predefined typedefs (`id`, `Class`) can appear when using `-x objective-c++`.
