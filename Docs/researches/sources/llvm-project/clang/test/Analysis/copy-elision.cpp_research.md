# Research: sources/llvm-project/clang/test/Analysis/copy-elision.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copy-elision.cpp`
Large semantic test for constructor elision under C++11/C++17 and `-analyzer-config elide-constructors=false`. Namespaces cover ctor initializers, ternary branches, address-lifetime tracking through copied/moved temporaries, destructor effects, and loop/argument cases; `ELIDE` macro normalizes expectations across standards. Risk/study note: this file is both a precision suite and a dangling-address bug farm, with many expectations changing when copy elision is disabled.
