# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/ELF/ELFConfig.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/ELF/ELFConfig.h`
Purpose: ELF-specific config extension for objcopy. Important symbols: `RemoveNoteInfo`, `ELFConfig` with default symbol visibility, per-symbol visibility matchers, entry-point transform function `EntryExpr`, and booleans like `AllowBrokenLinks`, `LocalizeHidden`, `VerifyNoteSections`. Dependencies: `CommonConfig.h`, `ELFTypes.h`. Integration role: augments `CommonConfig` with ELF-only transformations such as note removal and entry-point rewriting. Risks/study notes: `EntryExpr` is a function, so final entry address behavior can be arbitrary rather than a simple constant assignment.
