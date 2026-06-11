# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MIRFSDiscriminator.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MIRFSDiscriminator.h`
- Purpose: machine-function pass that adds flow-sensitive discriminators to MIR debug locations so cloned instructions in distinct MBBs get distinct discriminator bits.
- Important symbols: `MIRAddFSDiscriminators`, stored `FSDiscriminatorPass`, bit-range `[LowBit, HighBit)`, and metrics `getNumFSBBs` / `getNumFSSamples`.
- Dependencies/integration: uses `sampleprof` discriminator utilities and `MachineFunctionPass`; intended to support MIR-level sample profiling.
- Risks/study notes: correctness is bit-allocation-sensitive; pass constructor asserts valid bit ranges, implying multiple discriminator passes compose by reserved bit windows.
