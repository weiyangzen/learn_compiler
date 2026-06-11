# Research: sources/llvm-project/clang/test/CodeGen/aapcs-bitfield.c

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/aapcs-bitfield.c`
- Purpose: exhaustive IR regression test for ARM AAPCS bitfield lowering across little/big endian, `-faapcs-bitfield-load`, and `-fno-aapcs-bitfield-width`/default width behavior.
- Important symbols/config: many small structs (`st0`..`st17`, `zero_bitfield`, `zero_bitfield_ok`) and paired probe functions (`*_check_load`, `*_check_store`, `read_*`, `store_*`, `increment_*`). RUN lines cover `armv8-none-linux-eabi` and `armebv8-none-linux-eabi`, pipe IR through `opt -passes=mem2reg`, then check exact masks/shifts/loads/stores.
- Dependencies/integration: depends on Clang frontend ABI layout/codegen, LLVM IR canonicalization, and FileCheck. It is an ABI/codegen contract test, not a semantic C test.
- What it proves from visible cases:
  - Endianness changes extraction/insertion shifts and masks.
  - `volatile` can force wider or repeated read-modify-write sequences depending on flags.
  - `-fno-aapcs-bitfield-width` vs default width especially changes volatile access width for narrow base types (`st3`, `st4`, `st5`, `st9`, `st10`, `st16`).
  - Nested structs, packed structs, zero-width bitfields, and full-width bitfields all get dedicated coverage.
  - Some fields are expected to use byte accesses despite surrounding layout (`st4.c`, `st5.c`, `st17.c`), while others legitimately widen to container-sized accesses.
- Risks: very brittle to intentional IR reshaping, mem2reg changes, or ABI policy changes; broad surface means failures can come from layout, volatility, or RMW sequencing, not just one subsystem.
- Study notes: read it as a catalog of AAPCS rules. The most useful patterns are: endian-dependent `shl/ashr`, mask constants for stores, extra reloads under `-faapcs-bitfield-load`, and how zero-width bitfields split memory locations.
