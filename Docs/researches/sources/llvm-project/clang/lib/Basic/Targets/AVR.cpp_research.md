# Research: sources/llvm-project/clang/lib/Basic/Targets/AVR.cpp

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/AVR.cpp`
- Purpose: Implements AVR target CPU database lookup, architecture capability classification, asm escape expansion, and predefined macro emission.
- Important symbols/config: `MCUInfo` plus the large `AVRMcus[]` table map MCU/family names to predefine names, architecture code, and flash-bank count; helper predicates (`ArchHasELPM`, `ArchHasMOVW`, `ArchHas3BytePC`, etc.) translate architecture code into capabilities; `getTargetDefines()` emits `__AVR_ARCH__`, feature macros, and `__flash*` address-space aliases.
- Dependencies/integration: CPU validation and `-mmcu` behavior are table-driven entirely by visible source; asm escape handling (`%~`, `%!`) encodes backend-relevant differences in jump/call encoding and PC width.
- Risks: the MCU table is large and manually synchronized with GCC/avr-libc; missing or misclassified entries directly affect accepted CPU names and feature macros; architecture helper predicates deliberately approximate some families (`ArchHas3BytePC` comment notes known imprecision).
- Study notes: treat this file as the AVR compatibility database; when adding a chip, the MCU table entry and capability implications are the primary study targets.
