# Research: sources/llvm-project/clang/test/CodeGenCXX/clang-call-terminate.uwtable.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/clang-call-terminate.uwtable.cpp`
Checks that the helper `__clang_call_terminate` gets the right `uwtable` attribute under `-funwind-tables=0/1/2` while compiling with C++ exceptions enabled. Integration is between exception lowering and LLVM function attributes; the risk is target/runtime unwind metadata changing without updating helper emission.
