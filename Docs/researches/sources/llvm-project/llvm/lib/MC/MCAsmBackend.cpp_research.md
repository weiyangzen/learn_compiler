# Research: sources/llvm-project/llvm/lib/MC/MCAsmBackend.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCAsmBackend.cpp`
Purpose: provides target-independent `MCAsmBackend` default behavior and object-writer dispatch for different object formats.

Important symbols/configuration:
- `createObjectWriter` switches on `TargetObjectWriter->getFormat()` and constructs Mach-O, COFF, ELF, SPIR-V, Wasm, GOFF, XCOFF, or DXContainer writers.
- `createDwoObjectWriter` only supports COFF, ELF, and Wasm; other formats fatal-error.
- `getFixupKindInfo` returns builtin fixup metadata for generic data/sec-rel fixups.
- `maybeAddReloc` records relocations when a fixup is unresolved.
- `isDarwinCanonicalPersonality` encodes Mach-O-specific personality-symbol canonicalization.
- `getSubtargetInfo` fetches per-fragment subtarget state.

Dependencies:
- Depends on all target-independent object-writer classes and `Triple` object-format enumeration.

Integration role:
- This is the factory/utility layer between assembler backends and concrete object writers.
- Target-specific backends subclass this and inherit default fixup/relocation behavior unless overridden.

Risks:
- Format dispatch is exhaustive and fatal on unknown formats; adding a new object format requires updating this switch.
- Default `fixupNeedsRelaxationAdvanced` is conservative (`!Resolved`), so target backends needing finer behavior must override.

Study notes:
- This file is mostly glue, but it is the central place where MC output format selection happens.
