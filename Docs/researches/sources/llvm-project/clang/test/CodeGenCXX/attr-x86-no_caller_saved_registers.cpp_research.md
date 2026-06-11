# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-x86-no_caller_saved_registers.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-x86-no_caller_saved_registers.cpp`
- Purpose: confirms `no_caller_saved_registers` becomes an LLVM function attribute and is applied to indirect calls through annotated function pointers.
- Important symbols/config: `foo`, `S::bar`, `St::baz`, and global function pointer `foobar`; `main` checks the loaded function pointer is called with callsite attribute bundle `#[[ATTRS1]]`.
- Dependencies/integration: function and variable attribute propagation into indirect-call sites.
- Risks: only x86_64 targets are covered here. Study note: the attribute matters both on definitions and on calls through a pointer type carrying the attribute.
