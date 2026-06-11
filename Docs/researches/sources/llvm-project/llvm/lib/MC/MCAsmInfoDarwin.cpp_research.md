# Research: sources/llvm-project/llvm/lib/MC/MCAsmInfoDarwin.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoDarwin.cpp`
- Purpose: supplies Darwin/Mach-O assembly defaults. Major configuration includes `HasSubsectionsViaSymbols`, Mach-O-specific visibility/weak directives, byte-vs-log2 alignment rules, and relocation/debug settings such as `DwarfUsesRelocationsAcrossSections = false`.
- Dependencies/integration: `isSectionAtomizableBySymbols` inspects `MCSectionMachO` segment/name/type to decide whether symbol boundaries matter for dead stripping/atomization; `useCodeAlign` keys off `S_ATTR_PURE_INSTRUCTIONS`.
- Risks/study notes: atomization rules are format-specific and encoded as hardwired Mach-O section/type checks; changes to literal-pointer or Objective-C-related sections need careful review here.
