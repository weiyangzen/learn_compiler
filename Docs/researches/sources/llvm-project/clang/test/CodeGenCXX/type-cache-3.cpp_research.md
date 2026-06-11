# Research: sources/llvm-project/clang/test/CodeGenCXX/type-cache-3.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-cache-3.cpp`
Similar MSVC type-cache regression, but with an inline-defined static function and a function-pointer member in `z`. It checks both the call site and that the callee stores the incoming aggregate as expected, catching type-cache inconsistencies in aggregate-by-value handling.
