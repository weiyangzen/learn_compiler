# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-catch.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-catch.cpp`
IR test for Windows x64 C++ exceptions and catch lowering, covering catch-all, typed catches by value/reference, unnamed catches, nested catches, and a throw spec case. It validates `catchswitch`/`catchpad`/`catchret` structure, catch object storage conventions, and absence of lifetime markers for catch vars; risk is funclet formation or catch object ABI changes.
