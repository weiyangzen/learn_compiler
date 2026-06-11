# Research: sources/llvm-project/clang/test/CodeGen/builtins-arm.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-arm.c`
Large ARM32 builtin coverage file for thread pointer, cache flush, barriers/hints, coprocessor ops, register read/write builtins, prefetch, `vcvtr`, `cls`, and EH return registers. It mainly locks down mapping to the ARM-specific LLVM intrinsic surface and register-string metadata, with risk concentrated in operand packing for `mcrr/mrrc` and stringly-typed system-register accesses.
