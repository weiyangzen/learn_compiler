# Research: sources/llvm-project/clang/test/CodeGenCXX/call-with-static-chain.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/call-with-static-chain.cpp`
- Purpose: tests `__builtin_call_with_static_chain` on several return/ABI forms.
- Key pieces: extern C functions `f1..f4`, structs `A/B`, `_Complex float`, reference return, and `test()`; both 32-bit and 64-bit are checked.
- Integration / risks / study notes: validates injection of the hidden `nest` argument without disturbing scalar, `sret`, complex, or reference returns; strongly ABI-dependent.
