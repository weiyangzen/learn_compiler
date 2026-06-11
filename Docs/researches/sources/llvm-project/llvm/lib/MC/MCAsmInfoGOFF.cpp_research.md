# Research: sources/llvm-project/llvm/lib/MC/MCAsmInfoGOFF.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCAsmInfoGOFF.cpp`
- Purpose: provides GOFF/zOS assembly properties and section-switch emission. Base config sets GOFF directives/prefixes; helpers `emitCATTR` and `emitXATTR` serialize GOFF attribute records for section/element/part definitions.
- Dependencies/integration: tightly coupled to `MCSectionGOFF`, `MCSymbolGOFF`, and `GOFF::*` enums. `printSwitchToSection` recursively ensures parent sections are emitted before element/part references and emits aliases when external names exist.
- Risks/study notes: section emission mutates `Sec.Emitted` via `const_cast`, so ordering/statefulness matters. Unsupported `SymbolType` is fatal via `llvm_unreachable`, and attribute correctness depends on the parent/ADA relationships already being populated.
