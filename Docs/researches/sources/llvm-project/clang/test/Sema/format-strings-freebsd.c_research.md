# Research: sources/llvm-project/clang/test/Sema/format-strings-freebsd.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-freebsd.c`
FreeBSD/PS4/PS5 kernel `printf` extension test via `__freebsd_kprintf__`. `check_freebsd_kernel_extensions` validates `%b`, `%D`, `%r`, `%y`, and length-modifier handling, including auxiliary arguments and width-driven signatures. Integration role is platform format-dialect support in the format checker.
