# Research: sources/llvm-project/clang/test/CodeGen/builtin-unwind-init.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-unwind-init.c`
Single-purpose check that `__builtin_unwind_init()` lowers to `llvm.eh.unwind.init()`. This is ABI/exception-plumbing coverage with no extra semantic surface.
