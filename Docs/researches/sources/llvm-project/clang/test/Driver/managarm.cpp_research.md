# Research: sources/llvm-project/clang/test/Driver/managarm.cpp

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/managarm.cpp`
Purpose: validates Managarm toolchain integration for x86_64, aarch64, and riscv64, covering header search paths, dynamic linkers, CRT selection, and library search order for platform/libc++/static/shared cases. It depends on synthetic sysroots and GCC layouts under `Inputs/basic_managarm_tree`. Integration role: full toolchain plumbing test for a non-mainstream OS target. Risk: path expectations are long and exact, but that is the point.
