# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-win-ccs.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-win-ccs.cpp`
Purpose: Itanium-on-Windows-GNU test for Windows calling conventions when they appear in function types, references, member pointers, and templates. `func_as_ptr`, `funcRefType`, `memptrCCType`, `templateFnType`, `fnTemplate`, and `fnTempReturn` check `stdcall`/`fastcall`; a comment records a known `thiscall` limitation. Integration role: bridges Windows calling-convention decorations with Itanium type mangling. Risk: defaults differ between free function types and member-pointer contexts.
