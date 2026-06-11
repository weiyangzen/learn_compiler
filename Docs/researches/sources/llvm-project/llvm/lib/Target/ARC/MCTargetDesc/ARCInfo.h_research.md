# Research: sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCInfo.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCInfo.h`
Defines target-wide ARC condition-code enums independent of CodeGen. `ARCCC::CondCode` covers normal predicates; `ARCCC::BRCondCode` covers the reduced compare-and-branch predicate space.

Integration:
- Used by lowering, instruction printing, and branch manipulation code.
- Separating MC-stable enums here avoids dragging in heavier backend headers.

Study note:
- `Z` and `NZ` intentionally alias low 4 bits of `EQ`/`NE`, which matters for compact encoding/printing.
