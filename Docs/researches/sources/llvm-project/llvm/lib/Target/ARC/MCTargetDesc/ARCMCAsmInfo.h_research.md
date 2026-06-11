# Research: sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCMCAsmInfo.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCMCAsmInfo.h`
Declares the ARC `MCAsmInfoELF` subclass. Only custom API is the constructor; everything else is inherited.

Integration role:
- MC-layer target configuration object for ARC assembly syntax and DWARF behavior.

Study note:
- All meaningful policy is in the constructor implementation.
