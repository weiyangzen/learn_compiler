# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/PseudoProbePrinter.cpp

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/PseudoProbePrinter.cpp`
- Purpose: emits pseudo-probe records used for profile-guided sampling/inlining correlation.
- Important symbols: `emitPseudoProbe` reconstructs inline ancestry from `DILocation::getInlinedAt()`, canonicalizes coroutine-split names, memoizes GUID computation in `NameGuidMap`, optionally carries FS discriminators for block probes, and calls `MCStreamer::emitPseudoProbe`.
- Dependencies/configuration: depends on debug locations, `FunctionSamples::getCanonicalCoroFnName`, `PseudoProbeDwarfDiscriminator`, `EnableFSDiscriminator`, and streamer support for pseudo probes. Debug-only verification scans `llvm.pseudo_probe_desc` metadata.
- Integration role: AsmPrinter-side lowering path from IR/MIR pseudo-probe annotations into final asm/object pseudo-probe records, including inline stack encoding.
- Risks/study notes: inline stack GUID correctness depends on linkage names and coroutine canonicalization; in `#ifndef NDEBUG`, metadata descriptor mismatches only warn, so release builds skip this safety net.
