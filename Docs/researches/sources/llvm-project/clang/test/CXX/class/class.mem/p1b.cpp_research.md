# Research: sources/llvm-project/clang/test/CXX/class/class.mem/p1b.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/class/class.mem/p1b.cpp`
- Purpose: checks class completeness timing for default arguments and inline method definitions, and preserves diagnostic order via `FileCheck`.
- Key symbols: `A`, nested `B`, methods `a1`..`a7`, default arguments referencing later-declared constructors or undeclared identifiers `first/second/third`.
- Dependencies / role / risks: Parser ordering regression; important because class bodies are incrementally completed.
