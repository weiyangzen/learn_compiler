# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ptr-size-address-space.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ptr-size-address-space.cpp`
Purpose: compares Itanium vs MS mangling for Microsoft pointer-size/address-space qualifiers `__ptr32`, `__ptr64`, and `__uptr`. `f0`-`f3` cover params and returns on `x86_64-linux-gnu` and `x86_64-windows-msvc`. Integration role: documents that the same source extension is encoded very differently across ABIs. Risk: frontend type lowering may accidentally normalize these away on one side.
