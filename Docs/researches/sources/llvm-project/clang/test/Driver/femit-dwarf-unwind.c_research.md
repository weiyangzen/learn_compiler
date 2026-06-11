# Research: sources/llvm-project/clang/test/Driver/femit-dwarf-unwind.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/femit-dwarf-unwind.c`
Purpose: object-level test that `-femit-dwarf-unwind=no-compact-unwind` suppresses FDE generation on Darwin objects even with non-canonical compact unwind enabled. Dependencies: `llvm-objdump`. Role: unwind/debug section emission contract. Risk: object metadata policy changes.
