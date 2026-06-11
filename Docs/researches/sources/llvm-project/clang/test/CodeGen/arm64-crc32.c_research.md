# Research: sources/llvm-project/clang/test/CodeGen/arm64-crc32.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-crc32.c`
Purpose: tests AArch64 CRC builtin gating and LLVM intrinsic mapping. Important symbols are `crc32b/cb/h/ch/w/cw/d/cd`; configuration is `+crc` vs `-crc`, with a verify-only negative test that the builtins are rejected without the feature. Dependencies are `stdint.h` and the AArch64 CRC intrinsics namespace (`llvm.aarch64.crc32*`). Integration role: ensures correct zero-extension of small operands and the expected `d -> x`, `cd -> cx` 64-bit intrinsic mapping across Linux and Windows triples. Risk/study note: diagnostic gating is part of the behavior contract, not just codegen.
