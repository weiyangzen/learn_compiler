# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr9-64bit.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr9-64bit.c`
- Purpose: tests 64-bit-only Power9 XL-compatible builtins and their feature gating.
- Important symbols: `__builtin_ppc_cmpeqb`, `setb`, `maddhd`, `maddhdu`, `maddld`, `__extract_sig`, `__insert_exp`, `__builtin_ppc_addex`.
- Dependencies/config: positive runs on `pwr9` 64-bit triples; negative checks for 32-bit and for `pwr8`.
- Integration role: combines availability validation with lowering to `llvm.ppc.*` Power9 intrinsics.
- Risks/study notes: `extract_sig`/`insert_exp` need `power9-vector`, while arithmetic forms need `isa-v30-instructions`; the file distinguishes those feature classes explicitly.
