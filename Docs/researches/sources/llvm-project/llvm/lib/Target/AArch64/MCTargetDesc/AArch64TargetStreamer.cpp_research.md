# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64TargetStreamer.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64TargetStreamer.cpp`
- **Purpose / symbols:** Implements the base AArch64 target streamer, including constant-pool management, `.inst` byte emission, authenticated value emission, `.note.gnu.property` generation, and AArch64 ELF build-attribute subsection bookkeeping.
- **Dependencies / integration:** Uses `AssemblerConstantPools`, `MCStreamer`, ELF section APIs, and `AArch64AuthMCExpr`. Target-specific asm/object streamers build on this shared base; `createAArch64ObjectTargetStreamer` chooses ELF vs COFF streamers from the target triple.
- **Risks / study notes:** `finish()` has side effects beyond flushing pools, notably optional BTI note emission gated by `-aarch64-mark-bti-property`. Attribute subsection handling is mutable and stateful (`activateAttributesSubsection`), so ordering bugs can silently rewrite emitted build attributes.
