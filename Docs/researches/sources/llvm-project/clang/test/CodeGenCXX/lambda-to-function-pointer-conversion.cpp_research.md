# Research: sources/llvm-project/clang/test/CodeGenCXX/lambda-to-function-pointer-conversion.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/lambda-to-function-pointer-conversion.cpp`
- Purpose: regression against assertion failures when converting lambdas to function pointers under MS ABI.
- Important symbols/config: `Trivial`, `fnptr`, `test()`, `fnptr2`, `test2()`.
- Dependencies/integration: Windows MSVC19 target; checks generated `__invoke` wrappers allocate an unused capture object and call the lambda call operator correctly.
- Risks/study notes: ABI thunk correctness plus crash guard.
