# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRTargetObjectFile.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetObjectFile.cpp`
Purpose: defines AVR-specific ELF section placement for globals, especially program-memory address spaces.
Important symbols/configuration: initializes `.progmem.data` plus `.progmem1.data` through `.progmem5.data`; `SelectSectionForGlobal()` checks `AVR::isProgramMemoryAddress`, read-only-ness, `hasLPM()`, and `hasELPM()`.
Dependencies: `AVRTargetMachine`, ELF section APIs, address-space helpers from `AVR.h`.
Integration role: bridges IR address spaces to emitted ELF sections that match AVR flash/program-memory access rules.
Risks: unsupported subtarget capabilities only trigger `reportError()` and then fall back; mismatch between address space and CPU feature can surface late during assembly/object emission.
Study notes: key file for understanding how AVR’s multiple program-memory spaces become section names.
