# Research: sources/llvm-project/clang/test/CodeGen/arm64-former-microsoft-intrinsics.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-former-microsoft-intrinsics.c`
Purpose: codegen companion to the warning test, proving that once `<arm_acle.h>` is included the legacy spellings lower correctly. Key symbols are the same barrier/hint functions; checks target `llvm.aarch64.dmb/dsb/isb` and `llvm.aarch64.hint` with the expected immediates. Dependency is `arm_acle.h`. Integration role: preserves compatibility aliases from Microsoft-style names to ACLE/AArch64 builtins on Windows and Darwin in MS-compat mode. Risk/study note: if alias support is tightened or moved out of `arm_acle.h`, this file will catch it.
