# Research: sources/llvm-project/llvm/lib/MC/MCAsmInfoCOFF.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoCOFF.cpp`
- Purpose: defines COFF defaults in `MCAsmInfoCOFF` plus GNU/Microsoft variants. Important settings include `.comm`/`.lcomm` alignment conventions, disabled `.type/.size`, weak/comdat behavior, DWARF support, and COFF-specific capabilities like associative comdats and comdat constants.
- Dependencies/integration: `MCSectionCOFF::shouldOmitSectionDirective`, `setSelection`, and `MCAsmInfoCOFF::printSwitchToSection` turn section metadata (`Characteristics`, COMDAT symbol, uniqueness, selection kind) into concrete `.section` / `.linkonce` syntax.
- Risks/study notes: emission logic is heavily flag-driven and format-sensitive; unsupported COMDAT selection hits `assert(false)`. GNU COFF intentionally disables some comdat reuse, so behavior differs materially across COFF environments.
