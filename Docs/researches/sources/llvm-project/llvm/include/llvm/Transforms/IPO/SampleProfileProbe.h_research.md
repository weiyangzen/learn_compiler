# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/SampleProfileProbe.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/SampleProfileProbe.h`
- Purpose: pseudo-probe instrumentation, verification, and distribution-factor update support for sample-based profiling/AutoFDO.
- Important symbols: `PseudoProbeVerifier`, `SampleProfileProber`, `SampleProfileProbePass`, `PseudoProbeUpdatePass`, plus maps `BlockIdMap`, `InstructionIdMap`, `ProbeFactorMap`, `FuncProbeFactorMap`.
- Dependencies/integration: interacts with pass instrumentation callbacks, `TargetMachine`, `LazyCallGraph`, and sample-prof data types.
- Risks/study notes: verifier logic depends on conservation of probe distribution factors across passes; update pass exists because prelink transformations duplicate code and would otherwise distort postlink re-annotation.
