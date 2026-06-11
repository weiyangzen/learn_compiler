# Research: sources/llvm-project/llvm/lib/IR/PseudoProbe.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/PseudoProbe.cpp`
Purpose: helper routines for extracting and updating pseudo-probe information encoded either in `PseudoProbeInst` operands or in call-site debug discriminators. Important symbols: `extractProbe`, internal discriminator decoders, and `setProbeDistributionFactor`.
Dependencies/integration: bridges pseudo-probe intrinsics, `DILocation` discriminator packing helpers, `IRBuilder`, and non-intrinsic `CallBase` debug locs. Risks/study notes: only non-intrinsic calls are treated as discriminator-encoded probes; factor updates round through fixed-width integer encodings, so precision is intentionally lossy.
