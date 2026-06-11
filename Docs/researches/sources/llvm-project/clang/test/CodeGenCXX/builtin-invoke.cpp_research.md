# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-invoke.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-invoke.cpp`
- Purpose: tests lowering of `__builtin_invoke` for ordinary functions, functors, builtin-recognized libc calls, and member-function pointers.
- Key pieces: `call1`, `call_memptr`, `Callable`, and `std::reference_wrapper`; `memcpy` is declared as C linkage to check folding to `llvm.memcpy`.
- Integration / risks / study notes: confirms direct-call emission and member-pointer dispatch CFG shape; the member-pointer check is sensitive to virtual/nonvirtual lowering structure even though this specific member is nonvirtual.
