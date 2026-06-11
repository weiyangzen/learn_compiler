# Research: sources/llvm-project/llvm/include/llvm/MC/MCLabel.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCLabel.h`
- Purpose and key symbols: tiny value type for directional local labels, storing just an `Instance` counter; `MCContext` is the friend responsible for creation/uniquing.
- Integration, risks, study notes: used in assembler-local label management, not as a general symbol abstraction. Copy and assignment are deleted, reinforcing the “MCContext owns identity” model.
