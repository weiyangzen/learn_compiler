# Research: sources/llvm-project/llvm/lib/DWARFCFIChecker/Registers.h

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/Registers.h`
- Purpose: header-only helpers defining which registers the DWARF CFI checker tracks and how subregisters collapse to super-registers.
- Important symbols/config: `isSuperReg`, `getSuperRegs`, `getTrackingRegs`, and `getSuperReg`; filtering excludes artificial and constant registers.
- Dependencies/integration: uses `MCRegisterInfo` iteration over register classes and underpins register normalization in `DWARFCFIAnalysis`.
- Risks/study notes: “super register” semantics are central to the checker’s abstraction; multiple reg-class enumeration followed by sort/unique means duplicates are expected and intentionally normalized.
