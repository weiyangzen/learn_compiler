# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64ELFStreamer.cpp

Source group: `group-006425-2fff6902d14b`
Grouped report: `Docs/researches/groups/group-006425-2fff6902d14b_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64ELFStreamer.cpp`
- Purpose: AArch64-specific ELF streamer that adds ABI mapping symbols (`$x`, `$d`), emits target assembly directives, writes build attributes, and finalizes AArch64 ELF-only section metadata.
- Text streamer: `AArch64TargetAsmStreamer` prints directives such as `.variant_pcs`, `.arch`, `.arch_extension`, AArch64 Windows SEH directives, `.aeabi_attribute`, `.aeabi_subsection`, and `.inst`. It also mirrors attribute emissions into `AArch64TargetStreamer` state for parser/object consistency.
- Object streamer: private `AArch64ELFStreamer` subclasses `MCELFStreamer`. It tracks `LastEMS` per section and overrides `changeSection`, `reset`, `emitInstruction`, `emitBytes`, `emitValueImpl`, and `emitFill` so code regions get `$x` and data regions get `$d`.
- Mapping-symbol policy: with `ImplicitMapSyms`, new sections default to `EMS_A64` for text and `EMS_Data` otherwise. `finish` may inject ending mapping symbols at the end of sections so linker section concatenation starts in the correct state even for “dumb” linkers.
- ELF finalization: `AArch64TargetELFStreamer::finish` emits `.ARM.attributes`, adjusts file-symbol indices after inserting end mapping symbols, propagates `SHF_AARCH64_PURECODE` to an otherwise empty implicit `.text` if any execute-only section exists, and creates `.memtag.globals.static` containing `BFD_RELOC_NONE` relocations for memtagged symbols.
- Variant PCS: `emitDirectiveVariantPCS` marks the symbol’s `st_other` with `ELF::STO_AARCH64_VARIANT_PCS`.
- Dependencies: relies on `AArch64TargetStreamer`, `AArch64BuildAttributes`, ELF section/symbol MC classes, and the target options flag `ImplicitMapSyms`.
- Integration role: bridges textual assembly/object emission with AArch64 ELF ABI requirements that generic `MCELFStreamer` does not know about.
- Risks/study notes: symbol ordering is delicate in `finish`; the code rewrites assembler symbol arrays to keep ending mapping symbols adjacent to their sections and then updates FILE symbol indices. Mapping-symbol behavior depends on `ImplicitMapSyms`, so output can differ materially by option.
