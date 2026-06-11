# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MIRSampleProfile.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MIRSampleProfile.h`
- Purpose: machine-level sample profile loader pass for flow-sensitive SampleFDO in MIR.
- Important symbols: `MIRProfileLoaderPass`, stored profile filename, discriminator bit window, `MIRProfileLoader` ownership, and `MachineBlockFrequencyInfo *MBFI`.
- Dependencies/integration: combines `sampleprof` discriminator machinery, virtual file system access, machine-function pass lifecycle, and block-frequency analysis.
- Risks/study notes: constructor implies optional remapping/FS parameters; implementation details of how MIR profiles map onto MBBs/instructions are not visible here.
