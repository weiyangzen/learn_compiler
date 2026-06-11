# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p15-star-this-capture.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p15-star-this-capture.cpp`
- C++17 `[*this]` capture test emphasizing that star-this performs a copy of the enclosing object. Deleted copy constructors, read-only captures, and returning lambdas that reference local state produce the expected failures/warnings.
- The important symbol is `NonCopyable::foo` with lambdas `L`, `M`, `M2`, `M3`. Integration is new capture form semantics and lifetime analysis.
