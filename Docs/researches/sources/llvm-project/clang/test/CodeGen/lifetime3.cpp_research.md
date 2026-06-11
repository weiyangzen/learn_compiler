# Research: sources/llvm-project/clang/test/CodeGen/lifetime3.cpp

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/lifetime3.cpp`
Purpose: C++ analogue of lifetime-bypass testing, focused on C++17 switch init-statements. `no_switch_bypass` and `switch_bypass` ensure lifetime markers for switch init variable `b` and case-local objects are only emitted when control flow is safe. Dependencies are C++ CodeGen and `-O2`. Integration role: extends lifetime-bypass logic to C++ scope constructs. Risk: switch init-statement lifetime is a separate scope from case-local variables.
