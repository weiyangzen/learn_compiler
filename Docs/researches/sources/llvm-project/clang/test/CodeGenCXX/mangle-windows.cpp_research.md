# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-windows.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-windows.cpp`
Purpose: cross-checks MS vs Itanium-on-Windows naming for `__stdcall`, `__fastcall`, `extern "C"`, `__pascal`, methods, statics, and overloaded operators. Symbols `f1`-`f5`, `Foo::foo`, `Foo::bar`, and `operator++(Foo&)` show both decorated external names and mangled type identities. Integration role: protects backend symbol decoration on Windows targets independent of the main C++ ABI. Risk: operator and member-function cases are where calling-convention decoration is easiest to misplace.
