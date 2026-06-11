# Research: sources/llvm-project/llvm/lib/MC/MachObjectWriter.cpp

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MC/MachObjectWriter.cpp`
This is the main Mach-O object serializer. Visible responsibilities include reset/setup, symbol/address evaluation, section layout, symbol-table construction, relocation binding, load-command writing, and final object emission.

Important mechanics: `computeSectionAddresses` orders non-BSS before BSS and pads for gas compatibility; `computeSymbolTable` partitions linker-visible symbols into local/external/undefined vectors, sorts external/undefined lexicographically, assigns indices, then patches relocation entries’ extern/index bits; `bindIndirectSymbols` validates `.indirect_symbol` usage and assigns indirect-symbol bases by section type; `writeNlist` handles alias chains, undefined aliases as `N_INDR`, common-symbol encoding, and encoded Mach-O flags.

Integration role is central: it consumes `MCAssembler` layout/fixups, uses `TargetObjectWriter` for CPU/relocation policy, writes addrsig and call-graph-profile payloads, and emits Mach-O headers/load commands/section headers/relocs/symbol tables in one pass. Risks/study notes: many correctness decisions depend on atom/subsections-via-symbols logic in `isSymbolRefDifferenceFullyResolvedImpl`; some behavior is deliberately gas-compatible rather than format-minimal; and size/offset encoding is guarded by 32-bit checks, so large-object overflow paths are important when studying failure behavior.
