# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MachObjectWriter.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MachObjectWriter.cpp`
- **Purpose / symbols:** Implements Mach-O relocation recording for AArch64. `AArch64MachObjectWriter::recordRelocation` classifies fixups, maps them to `MachO::ARM64_RELOC_*` kinds, handles addends, local vs external relocations, subtractor pairs, PAGE/PAGEOFF relocations, and authenticated-pointer relocations.
- **Dependencies / integration:** Depends on AArch64 fixup kinds/specifiers, Darwin `MCAsmInfo`, Mach-O writer APIs, and `AArch64AuthMCExpr`. It is the final object-format translation layer from MC fixups/specifiers into concrete Mach-O relocation records.
- **Risks / study notes:** This file is full of target/object-format edge cases and explicit error paths; unsupported symbol forms are intentionally rejected. Authenticated relocation packing is especially important: discriminator, key, diversity flag, and addend are encoded into a 64-bit relocation payload.
