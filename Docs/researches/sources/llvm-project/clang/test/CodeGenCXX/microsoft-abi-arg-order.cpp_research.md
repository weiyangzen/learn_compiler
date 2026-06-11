# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-arg-order.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-arg-order.cpp`
Validates MS ABI argument construction/destruction order for by-value class arguments under both x86 `inalloca` and x64 direct pointer passing. `foo(A a, A b, A c)` and `call_foo()` lock down left-to-right destruction, right-to-left evaluation, and unwind cleanup of partially constructed arguments; this is a key ABI/lifetime test, with risk concentrated in EH cleanup ordering and inalloca layout.
