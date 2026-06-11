# Research: sources/llvm-project/clang/test/Driver/femit-dwarf-unwind.s

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/femit-dwarf-unwind.s`
Purpose: assembler analogue of the previous test, using explicit `.cfi_*` directives. Role: ensures cc1as path honors the same unwind-emission policy. Risk: divergence between assembler and C-family compilation paths.
