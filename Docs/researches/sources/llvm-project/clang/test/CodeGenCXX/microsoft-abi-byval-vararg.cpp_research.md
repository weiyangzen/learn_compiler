# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-byval-vararg.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-byval-vararg.cpp`
Validates that non-trivial by-value class arguments in varargs contexts are packed into `inalloca` argument blocks on i686 Windows, both for a user-defined `foo(A, ...)` and for calls to plain vararg functions with fixed leading ints. Risk is mislayout of mixed fixed/vararg inalloca records, especially when a class object appears after several scalar fixed arguments.
