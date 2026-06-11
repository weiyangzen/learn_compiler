# Research: sources/llvm-project/clang/test/CodeGen/arm64ec-varargs.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64ec-varargs.c`
Purpose: tests ARM64EC variadic ABI behavior for small aggregates. Important symbols are `A`, `B`, `C`, `f`, and `g`; `f` shows `A` consumed directly from the varargs area as 8 bytes, while `B` and `C` are passed indirectly via pointers and copied out with `memcpy`, and `g` materializes the needed byval temporaries before the variadic call. There are no header dependencies. Integration role: documents ARM64EC’s hybrid vararg lowering, which differs from both plain Windows ARM64 and SysV-like expectations. Risk/study note: this file is a good reminder that fixed-parameter coercion rules do not automatically match vararg rules.
