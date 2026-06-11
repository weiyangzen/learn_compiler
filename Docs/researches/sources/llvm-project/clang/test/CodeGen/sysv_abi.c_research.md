# Research: sources/llvm-project/clang/test/CodeGen/sysv_abi.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/sysv_abi.c`
Purpose: verifies per-function `sysv_abi` overrides on x86_64 across Windows-like and SysV triples. `take_stringref` must receive `struct StringRef` as split scalar args, while `take_m256`/`take_m512` should receive vectors directly only when AVX/AVX512 features permit it; otherwise they are passed byval. Risk is mixing SysV aggregate classification with the default Win64 rules.
