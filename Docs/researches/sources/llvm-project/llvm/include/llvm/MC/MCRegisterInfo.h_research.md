# Research: sources/llvm-project/llvm/include/llvm/MC/MCRegisterInfo.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCRegisterInfo.h`
- Purpose and key symbols: table-driven register-file metadata access. It stores register descriptors/classes, subreg indices, regunit tables, DWARF/SEH/CodeView mappings, encodings, alias cache, and exposes iterators/ranges over subregs, superregs, regunits, regunit roots, and aliases.
- Integration, risks, study notes: this is the main physical-register query service used by printers, analyzers, schedulers, and rewriters. Many relations are encoded as differential lists and raw tables initialized by generated code, so understanding iterator decoding (`DiffListIterator`, `MCRegUnitIterator`) is key when debugging alias/subregister behavior.
