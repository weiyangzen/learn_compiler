# Research: sources/llvm-project/clang/test/CodeGen/temporary-lifetime-exceptions.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/temporary-lifetime-exceptions.cpp`
Purpose: checks that `llvm.lifetime.end` is emitted for nested temporaries even on exception unwinding. Important symbols are `A`, `Baz`, and `Test1`; config uses `-fexceptions -fcxx-exceptions -std=c++11 -O1`, and the key risk is EH cleanup regression where partially constructed temporaries lose lifetime markers.
