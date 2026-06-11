# Research: sources/llvm-project/clang/test/Sema/x86-fixed-global-register.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/x86-fixed-global-register.c`
Covers fixed global register variables on x86/x86_64, including register reservation features like `+reserve-r11` and `+reserve-edi`. Important symbols are the `register ... __asm__("...")` globals testing accepted register names and width matching; risk is ABI-sensitive target policy around which registers may be pinned globally.
