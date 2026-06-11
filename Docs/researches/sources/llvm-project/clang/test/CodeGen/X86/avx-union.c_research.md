# Research: sources/llvm-project/clang/test/CodeGen/X86/avx-union.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx-union.c`
- Purpose: ABI classification test for unions containing large vector members.
- Configuration: compares modern behavior with legacy Clang ABI compatibility and console targets; distinguishes AVX vs AVX-512 feature sets.
- Important symbols: `union M256`, `union M512`, globals `m1/m2`, externs `foo1/foo2`, and `test()` which passes those unions as arguments.
- Dependencies: hand-written vector typedefs using `__vector_size__`, FileCheck prefixes `CHECK`, `CHECK-LEGACY`, `AVX`, `AVX512`, `AVX512-LEGACY`.
- Integration role: verifies whether union arguments are passed in vector registers or byval memory, which is directly ABI- and toolchain-relevant.
- Risks/study notes: comment notes the intended SysV classification (`SSE` + `SSEUP` chunks); this file is a compact reference for historical ABI drift in Clang.
