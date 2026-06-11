# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-stackaddress.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-stackaddress.cpp`
- Purpose: smoke test for `__builtin_stack_address` lowering.
- Key pieces: `S::a()` and lambda-based `two()` both return the builtin result; checks use `llvm-cxxfilt` to match demangled names.
- Integration / risks / study notes: verifies the builtin maps to `llvm.stackaddress.p0` both in a member function and inside a closure call operator; low risk, mostly guarding intrinsic plumbing.
