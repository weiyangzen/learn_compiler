# Research: sources/llvm-project/clang/test/CodeGen/X86/fp128-abi.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/fp128-abi.c`
Validates x86_64 Linux ABI handling for `__float128` in plain values and structs, under both `+sse2` and `-sse2`. The important symbols are `st1`, `st2`, and functions `h1`–`h4`, which show that a single-`__float128` struct is passed/returned directly as `fp128`, while a mixed struct uses `sret` for return and `byval` for argument passing.

This is ABI-focused rather than arithmetic-focused, guarding Clang’s aggregate classification for quad-precision types. Risk is intentionally narrow layout coverage; study note: `st1` vs `st2` is the minimal contrast showing when Clang stops using register-style `fp128` passing.
