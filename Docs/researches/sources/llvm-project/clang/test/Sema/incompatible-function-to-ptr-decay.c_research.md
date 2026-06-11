# Research: sources/llvm-project/clang/test/Sema/incompatible-function-to-ptr-decay.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/incompatible-function-to-ptr-decay.c`
Purpose: regression for decaying a function to a pointer in contexts where the destination pointer carries incompatible address space or overflow-behavior qualifiers. Important symbols/config: experimental overflow behavior types, `opencl_global`, `__ob_wrap`, `__ob_trap`, and `foo()` passed where `int *`-like pointers are expected; integration role is qualifier-rich pointer conversion checking; risk/study note: this reaches beyond ordinary C pointer rules into target/extension qualifiers.
