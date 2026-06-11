# Research: sources/llvm-project/clang/test/AST/ByteCode/libcxx/non-const-local-temporary.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/libcxx/non-const-local-temporary.cpp`
No-diagnostics structured-binding test using a minimal `std::ranges::subrange` tuple protocol. `auto [first, last] = r; last = a;` ensures decomposition of a non-const local temporary range object yields assignable bindings without lifetime mishandling; integration role is local-temporary lifetime plus tuple-like decomposition.
