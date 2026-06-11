# Research: sources/llvm-project/clang/test/CodeGen/X86/fsgsbase-builtins.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/fsgsbase-builtins.c`
Tests that FSGSBASE builtins map to the expected LLVM x86 intrinsics when `+fsgsbase` is enabled on x86_64 Darwin. The functions are straightforward wrappers for `_readfsbase_u32/u64`, `_readgsbase_u32/u64`, `_writefsbase_u32/u64`, and `_writegsbase_u32/u64`.

Its integration role is header-to-IR coverage for privileged-ish base-register access operations, ensuring type width and intrinsic names line up. Risk is limited scope: only intrinsic selection is checked, not instruction encoding, privilege constraints, or 32-bit target behavior.
