# Research: sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCMCAsmInfo.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCMCAsmInfo.cpp`
Defines ARC ELF asm properties. It enables DWARF CFI/debug info, sets data directives, comment syntax, visibility-attribute behavior, and BSS section style.

Important configuration:
- `.short`, `.word`, `.space`; no 64-bit data directive.
- `CommentString = ";"`.
- Uses DWARF CFI with `DwarfRegNumForCFI = true`.

Integration:
- Registered via `createARCMCAsmInfo` in `ARCMCTargetDesc.cpp`.
- Influences asm printer, streamer, and MC layer formatting.

Study note:
- Hidden/protected visibility attrs are marked invalid here, which constrains emitted directives.
