# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64TargetStreamer.h

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64TargetStreamer.h`
- **Purpose / symbols:** Declares the base streamer plus ELF and WinCOFF specializations. The base class covers constant pools, authenticated values, note emission, `.inst`, AArch64 build attributes, and a large virtual interface for ARM64 Windows unwind directives.
- **Dependencies / integration:** Bridges MC streaming with object-format-specific policy, and exposes hooks consumed by assembler parsers or target streamer implementations. The ELF subclass owns attribute-section emission; the COFF subclass implements Windows unwind directive lowering.
- **Risks / study notes:** Large virtual surfaces can hide dead or format-specific behavior; many methods are no-ops unless the corresponding object-format streamer overrides them. The anonymous forward declaration of `AArch64ELFStreamer` signals a tight but local coupling to ELF-only implementation details.
