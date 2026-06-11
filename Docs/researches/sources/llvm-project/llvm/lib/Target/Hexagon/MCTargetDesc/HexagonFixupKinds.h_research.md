# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonFixupKinds.h

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonFixupKinds.h`
Defines the authoritative Hexagon target-fixup enum and a few fixup bitmap constants used by encoding/apply-fixup logic. Integration is central for the code emitter, asm backend, and ELF writer; the biggest risk is order coupling, because tables elsewhere explicitly assume this enum order.
