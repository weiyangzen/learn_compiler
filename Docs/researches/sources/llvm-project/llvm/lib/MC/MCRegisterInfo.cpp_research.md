# Research: sources/llvm-project/llvm/lib/MC/MCRegisterInfo.cpp

Source group: `group-006361-ac14457673cb`
Grouped report: `Docs/researches/groups/group-006361-ac14457673cb_research.md`

## `sources/llvm-project/llvm/lib/MC/MCRegisterInfo.cpp`
- Purpose: core register metadata helpers for aliasing, subregister lookup, DWARF/SEH/CodeView register-number translation, overlap testing, and artificial register-unit detection.
- Important symbols:
  - `MCRegAliasIteratorImpl`: internal iterator walking regunits -> roots -> superregs to enumerate aliases.
  - `getCachedAliasesOf`: memoizes deduplicated aliases per register and appends the register itself as a sentinel/cache marker.
  - `getMatchingSuperReg`, `getSubReg`, `getSubRegIndex`: subregister/superregister navigation using target-generated tables.
  - `getDwarfRegNum`, `getLLVMRegNum`, `getDwarfRegNumFromDwarfEHRegNum`, `getSEHRegNum`, `getCodeViewRegNum`: debug/unwind numbering bridges.
  - `regsOverlap`, `isArtificialRegUnit`: structural queries over regunits.
- Dependencies/integration:
  - Works on top of target-populated register tables and iterator abstractions from `MCRegisterInfo.h`.
  - Consumed broadly by assemblers, debuggers, unwind emitters, and any code needing physical-register relationship queries.
- Notable behavior/configuration:
  - Alias cache sorting/uniquing is mandatory because `MCRegAliasIteratorImpl` explicitly does not guarantee order or uniqueness.
  - DWARF lookups use sorted `DwarfLLVMRegPair` tables plus `lower_bound`.
  - CodeView mapping is treated as mandatory when queried: missing table or unknown register causes `report_fatal_error`.
- Risks/study notes:
  - `getCachedAliasesOf` uses “self at end” as a sentinel, so consumers must know whether to include or ignore it.
  - `regsOverlap` assumes regunit iterators are ordered and comparable; correctness depends on table invariants.
  - `getCodeViewRegNum` is a hard-fail API, unlike the optional-return style used for LLVM/DWARF reverse mapping.
