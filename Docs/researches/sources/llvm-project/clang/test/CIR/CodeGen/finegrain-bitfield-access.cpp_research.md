# Research: sources/llvm-project/clang/test/CIR/CodeGen/finegrain-bitfield-access.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/finegrain-bitfield-access.cpp`
Validates `-ffine-grained-bitfield-accesses`, which changes record storage decomposition and emits `cir.get_bitfield`/`cir.set_bitfield` against narrower storage units. Important symbols are `S1/S2/S3` and fields `f1..f5`; the ABI-sensitive risk is alignment and storage-unit partitioning, especially where some fields become direct byte/halfword loads/stores.
