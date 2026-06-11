# Research: sources/llvm-project/clang/test/CodeGen/constexpr-c23-internal-linkage.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/constexpr-c23-internal-linkage.c`
- Purpose: checks C23 `constexpr` variables are emitted with internal linkage and can back address-taken globals.
- Important symbols/configuration: `constexpr` globals `var_int`, `var_char`, `var_float`; pointer globals `p_i`, `p_c`, `p_f`; `-std=c23`.
- Dependencies/integration/risk/study notes: small but important language-mode test for new C23 storage/linkage rules; relevant to ABI because pointer initializers must reference internal constants correctly.
