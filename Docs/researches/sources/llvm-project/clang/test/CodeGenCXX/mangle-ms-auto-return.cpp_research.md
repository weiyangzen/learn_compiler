# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-return.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-return.cpp`
Purpose: large C++17 MS ABI test for deduced return types: `auto`, `const/volatile auto`, `auto*`, function-pointer auto, `auto&`, `auto&&`, `decltype(auto)`, lambdas with deduced returns, trailing returns, address-space pointers, and member pointers. Key templates are `AutoT`, `PtrAutoT`, `FuncPtrAutoT`, `RefAutoT`, `DecltypeAutoT`, `AutoMemberDataPtrT`, and `AutoMemberFuncPtrT`; config uses MSVC compatibility 19.20 with delayed template parsing. Integration role: separates template deduced-return mangling from non-template cases and preserves Clang’s historical lambda scheme. Risk/study: void qualifiers, reference collapse, and lambda return spelling are the main sharp edges.
