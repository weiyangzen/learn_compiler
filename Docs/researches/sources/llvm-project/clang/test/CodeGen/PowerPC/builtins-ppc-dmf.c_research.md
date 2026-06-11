# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-dmf.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-dmf.c`
Purpose: Large CodeGen regression test for future PowerPC DMR/DMF and MMA-related builtins, covering matrix-like registers (`__dmr1024`, `__dmr2048`) and crypto/hash/pad helpers.

Important symbols/configuration: Tests `__builtin_mma_dmxvi8gerx4*` families, basic DMR ops (`dmsetdmrz`, `dmmr`, `dmxor`, `build_dmr`, `disassemble_dmr`), hash helpers (`dmsha2hash`, `dmsha3hash`, `dmsha256hash`, `dmsha512hash`, `dmsha3dw`, `dmcryshash`), and many `dmxxsha*pad` convenience builtins. The IR checks pin exact intrinsic names, preserved immediate selector encodings, alignment requirements (`128`/`256`), pointer attributes, and TBAA for `__vector_pair`, `__dmr1024`, `__dmr2048`, and plain char loads.

Dependencies: Requires `-target-cpu future` and backend support for these opaque register container types. AIX and ELF triples are checked separately because of function signature spelling differences.

Integration role: This file is a dense frontend-to-IR conformance suite for a large future-ISA builtin surface. It verifies both in-place mutation builtins that take register pointers and pure-producing builtins that return new wide values through stores.

Risks: The test is broad but mechanically checks IR text, so it is brittle to intrinsic renaming, metadata reshaping, or frontend attribute tuning. It does not validate legality of alternate immediate values beyond the chosen examples, and many source locals exist only to force loads/stores of opaque types.

Study notes: Group the builtins by pattern rather than by name volume: “gerx4” MMA-like accumulators, DMR construction/disassembly, SHA2/SHA3 transforms, and SHA-family padding helpers. Many convenience builtins are aliases over a smaller intrinsic set plus fixed immediate selector tuples.
