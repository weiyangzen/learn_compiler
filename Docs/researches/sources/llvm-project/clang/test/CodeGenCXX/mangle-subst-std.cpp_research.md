# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-subst-std.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-subst-std.cpp`
Purpose: Itanium substitution test focused on standard-library abbreviations and RTTI/vtable names. It defines toy `std::allocator`, `basic_string`, `basic_ios`, `basic_istream`, `basic_ostream`, and `basic_iostream`, then checks names like `Sa`, `Sb`, `Ss`, `Si`, `So`, `Sd`, plus vtables/VTTs and `std::set_terminate`. Integration role: protects special substitutions for standard library types without over-applying them to non-`std` lookalikes. Risk: nested namespace `N::std` is the explicit false-positive guard.
