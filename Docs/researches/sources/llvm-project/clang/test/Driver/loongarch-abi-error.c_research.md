# Research: sources/llvm-project/clang/test/Driver/loongarch-abi-error.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-abi-error.c`
Purpose: negative ABI-validation test for invalid 32-bit/64-bit LoongArch ABI combinations. Important checks are exact `unknown target ABI` diagnostics for impossible `-mabi` values; integration role is frontloaded target-ABI validation. Risk: narrow but useful for preventing silent fallback.
