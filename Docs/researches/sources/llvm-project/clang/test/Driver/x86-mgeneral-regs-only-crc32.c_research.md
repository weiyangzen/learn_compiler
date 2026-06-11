# Research: sources/llvm-project/clang/test/Driver/x86-mgeneral-regs-only-crc32.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86-mgeneral-regs-only-crc32.c`
Explores the interaction of `-mgeneral-regs-only` with `-mcrc32`, `-msse4.2`, and `-mavx2`. The key behavior is that general-regs-only strips FP/SIMD features unless later options re-enable them, while CRC32 remains usable when explicitly present; the IR feature strings make this ordering visible.
