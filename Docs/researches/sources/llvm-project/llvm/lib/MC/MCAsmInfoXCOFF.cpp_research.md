# Research: sources/llvm-project/llvm/lib/MC/MCAsmInfoXCOFF.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoXCOFF.cpp`
- Purpose: configures AIX/XCOFF assembly rules and section switching. Important settings include disabled ASCII directives, forced `.vbyte` for 16/32-bit data, quoted-name restrictions, LEB128 override behavior, AIX exception model, and XCOFF-specific symbol character policy.
- Dependencies/integration: `printSwitchToSection` dispatches on `MCSectionXCOFF` kind, mapping class, csect type, and DWARF subtype flags, with helpers like `printCsectDirective`; uses `report_fatal_error` for unsupported kind/class combinations.
- Risks/study notes: logic is branchy and encodes many XCOFF invariants directly; wrong `SectionKind`/mapping-class pair is treated as fatal. The AIX-specific name acceptance override is important because it feeds both parsing and rename behavior elsewhere.
