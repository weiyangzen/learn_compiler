# Research: sources/llvm-project/clang/test/CodeGenCXX/vararg-non-pod-ms-compat.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vararg-non-pod-ms-compat.cpp`
Purpose: document MS compatibility behavior for passing non-POD C++ objects to ellipsis functions on Win32/Win64. `test(X x)` shows x86 using `inalloca` aggregate passing and x64 flattening to the underlying `int` payload load, with no `llvm.trap`. Integration role is compatibility, not standard conformance.
