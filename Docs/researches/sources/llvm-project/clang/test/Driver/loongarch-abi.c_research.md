# Research: sources/llvm-project/clang/test/Driver/loongarch-abi.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-abi.c`
Purpose: verifies default and explicit LoongArch ABI selection from both target triple suffixes and `-mabi`, with command-line override precedence. Important symbol is `"-target-abi"` in `-###` output for `ilp32*` and `lp64*`; integration role is driver ABI derivation/canonicalization. Study note: this is the reference test for triple-implied ABI vs explicit ABI override.
