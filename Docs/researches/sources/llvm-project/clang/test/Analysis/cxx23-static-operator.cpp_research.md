# Research: sources/llvm-project/clang/test/Analysis/cxx23-static-operator.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx23-static-operator.cpp`
C++23 static-operator inlining test. `Adder::operator()` and `StaticSubscript::operator[]` must behave like normal callable entities, with constructor-built arguments (`DataWithCtor`) preserving precise field values through the call.
