# Research: sources/llvm-project/llvm/include/llvm/MC/MCPseudoProbe.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCPseudoProbe.h`
- Purpose and key symbols: full pseudo-probe encode/decode framework for AutoFDO. Defines probe descriptors (`MCPseudoProbe`, `MCDecodedPseudoProbe`, `MCPseudoProbeFuncDesc`), inline-context trees, per-section/probe tables, address-to-probe maps, and `MCPseudoProbeDecoder` for rebuilding probe and inline-context data from emitted sections.
- Integration, risks, study notes: spans both emission (`MCObjectStreamer`) and analysis/disassembly use cases. The code relies heavily on pointer-stable tree storage, GUID-based function identity, and address-delta encoding; study the tree shapes (`MCPseudoProbeInlineTree` vs `MCDecodedPseudoProbeInlineTree`) and the comments on encoding format first.
