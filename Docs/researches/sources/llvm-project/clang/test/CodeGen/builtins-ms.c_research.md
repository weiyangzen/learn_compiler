# Research: sources/llvm-project/clang/test/CodeGen/builtins-ms.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-ms.c`
- Purpose: verifies MS-style stack allocation builtins on 32-bit Windows targets.
- Important setup: compiled with `-fms-extensions -triple i686-pc-win32`. `capture(void *)` forces the allocated pointer to be materialized and used.
- Important symbols: `test_alloca()` checks `_alloca(n)` lowers to LLVM `alloca` with 16-byte alignment; `test_alloca_with_align()` checks `__builtin_alloca_with_align(n, 64)` becomes an `alloca` aligned to 8 bytes.
- Dependencies/integration: covers Clang’s Microsoft-compat builtin handling and alignment interpretation in CodeGen.
- Risks/study notes: the alignment argument to `__builtin_alloca_with_align` is in bits, so the observed IR alignment is bytes. This file is small but useful for understanding Clang’s MS extension lowering rules.
