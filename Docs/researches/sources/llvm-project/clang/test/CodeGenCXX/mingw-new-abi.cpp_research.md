# Research: sources/llvm-project/clang/test/CodeGenCXX/mingw-new-abi.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-new-abi.cpp`
Purpose: verifies MinGW/Cygwin calling-convention difference for member function declarations. Key symbol is `test1::foo::f`, where MinGW uses `x86_thiscallcc` and Cygwin does not. Dependencies/integration: target triple-specific ABI switch, not semantics. Risks/study notes: tiny but valuable for catching backend CC regressions across GNU Windows targets.
