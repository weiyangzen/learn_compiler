# Research: sources/llvm-project/clang/test/CodeGenCXX/partial-init.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/partial-init.cpp`
Purpose: regression for partial initialization of a static array containing a non-trivial member. Important symbols: `std::string`, `Foo`, `table`, and `__cxx_global_var_init`; check mainly asserts no bad `unreachable` after constructor invoke. Dependencies/integration: global initialization plus EH-enabled C++11. Risks/study notes: tiny but valuable because static initializer cleanup bugs often surface as malformed CFG.
