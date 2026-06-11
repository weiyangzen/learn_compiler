# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.td

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.td`
- Purpose: TableGen definition of AVR registers, subregisters, alt names, register pairs, register classes, and status register class.
- Important symbols/configuration: single-byte regs `R0`..`R31`, `SPL/SPH`, paired regs like `R31R30`/`R29R28`/`R27R26`, pseudo unaligned pairs like `R26R25`, subregs `sub_lo`/`sub_hi`, alt-name index `ptr`, and many register classes (`GPR8`, `LD8`, `DREGS`, `PTRREGS`, `PTRDISPREGS`, `DREGSNOZ`, `GPRSP`, `CCR`).
- Integration role: generated tables from here define legal allocation spaces, subregister relationships, inline asm register-class matching, pointer register naming, and dwarf numbering used throughout the backend.
- Dependencies: feeds generated register-info code included by `AVRRegisterInfo.h/.cpp` and referenced by instruction definitions in `AVRInstrInfo.td`.
- Risks: class membership is policy-heavy. Excluding `Z` from `GPR8NOZ`/`DREGSNOZ` is a correctness workaround for stack-frame pseudos; changing register-class contents can silently affect allocation, inline asm, and pseudo expansion legality.
- Study notes: `DREGS` includes both aligned and pseudo unaligned pairs; that is a major AVR backend trick that explains many wide-op and ABI allocation paths.
