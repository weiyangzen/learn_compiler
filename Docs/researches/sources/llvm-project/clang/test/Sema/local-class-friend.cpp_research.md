# Research: sources/llvm-project/clang/test/Sema/local-class-friend.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/local-class-friend.cpp`
Purpose: positive test that local classes can friend each other and access private members accordingly. Important symbols/config: nested classes `c1` and `c2` inside `foo()`, `friend class c2;`, and private `testVar`; integration role is C++ access-control coverage in local class scopes; risk/study note: pure acceptance test.
