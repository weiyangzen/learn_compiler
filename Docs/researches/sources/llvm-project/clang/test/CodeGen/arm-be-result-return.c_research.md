# Research: sources/llvm-project/clang/test/CodeGen/arm-be-result-return.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-be-result-return.c`
Purpose: checks big-endian ARM composite return packing for small structs/unions per AAPCS section 5.4: returned as if loaded from memory into `r0`. Important symbols/config: union `Us`, struct `Ss`, `callee_*` and `caller_*`, and IR patterns involving `zext`, `shl`, `lshr`, `trunc`; integration is ABI-correct small aggregate return packing/unpacking on big-endian ARM. Risks/study notes: endianness-sensitive packing bugs here are subtle and often only show up in cross-module calls.
