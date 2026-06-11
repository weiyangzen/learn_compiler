# Research: sources/llvm-project/clang/test/DebugInfo/CXX/anon-union-vars.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/anon-union-vars.cpp`
Purpose: ensures anonymous-union members become distinct globals/locals in debug info, including nested anonymous union/struct members and template static unions. Key symbols are globals `c/d/a/b`, local union members `i/c`, and template `buildBytes`. Integration is artificial variable/member synthesis for anonymous aggregates.
