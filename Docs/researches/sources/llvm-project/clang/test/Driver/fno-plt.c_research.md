# Research: sources/llvm-project/clang/test/Driver/fno-plt.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fno-plt.c`
Tests target support for `-fno-plt`: accepted on AArch64 and x86_64, ignored with warning on unsupported targets like `powerpc64` and `aarch64-windows`, and overridden by later `-fplt`. Important integration point is unused-argument diagnostics rather than runtime PLT behavior.
