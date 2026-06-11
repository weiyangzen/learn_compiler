# Research: sources/llvm-project/llvm/include/llvm/MC/MCContext.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCContext.h`
Purpose: master allocation/context object for MC assembly, owning symbols, sections, source managers, debug state, macros, diagnostics, and object-format-specific uniquing maps. Important symbols: `MCContext`, `Environment` enum, symbol creation/lookup APIs, per-format `get*Section` factories, DWARF/CodeView state, macro table, diagnostic hooks, and placement `new` helpers at file end. Dependencies: extensive: section/symbol subclasses, dwarf/codeview, allocators, source manager, triple, asm info/register/subtarget/object info. Integration role: shared mutable backbone across parser, streamer, assembler, and object writer. Risks/study notes: it mixes long-lived identity/state with per-module resettable state; object-format-specific uniquing rules are intricate; many APIs return borrowed/lifetime-tied pointers allocated from bump allocators.
