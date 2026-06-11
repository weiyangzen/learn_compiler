# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-eval-order.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-eval-order.cpp`
Purpose: checks C++17 sequencing rules across postfix calls, member access, subscripting, new-expressions, `.*`/`->*`, assignments, shifts, comma, and `&&`/`||`. Important symbols are helper factories `make_a/b/c`, overloaded operators on `A/B/C`, and target-specific `CHECK-ITANIUM` vs `CHECK-WINDOWS` expectations. Study note: the file’s value is in relative call ordering, not result values; several comments document known ABI limitations on Windows destructor order.
