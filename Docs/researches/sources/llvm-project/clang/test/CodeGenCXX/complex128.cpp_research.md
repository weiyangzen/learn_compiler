# Research: sources/llvm-project/clang/test/CodeGenCXX/complex128.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/complex128.cpp`
Very small lowering test for GCC-compatible `__complex128` defined via `mode(TC)`, checking it maps to an alloca of `{ fp128, fp128 }`. Integration is frontend extended-type parsing to LLVM scalar/aggregate representation; the risk is nonstandard mode handling diverging from GCC headers.
