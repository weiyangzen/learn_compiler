# Research: sources/llvm-project/llvm/lib/CodeGen/PseudoProbeInserter.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PseudoProbeInserter.cpp`
- Purpose: inserts machine `PSEUDO_PROBE` instructions for callsites whose debug discriminator encodes pseudo-probe metadata, enabling sample-profile correlation.
- Important symbols/config: `ShouldRun` is enabled only if module metadata `PseudoProbeDescMetadataName` exists; `runOnMachineFunction` scans call instructions, decodes discriminator fields via `PseudoProbeDwarfDiscriminator::*`, and builds probes with function GUID, probe index, type, and attributes.
- Dependencies/integration: depends on debug locations, `PseudoProbe` IR metadata conventions, `TargetInstrInfo`, and `FunctionSamples::getCanonicalCoroFnName` to normalize coroutine split linkage names before GUID computation.
- Risks/study notes: the pass reorders trailing/dangling probes to precede the first real instruction in a block, or deletes them entirely if a block has no real instructions, explicitly trading completeness for more accurate offline sample attribution; only callsites with pseudo-probe discriminators are touched.
