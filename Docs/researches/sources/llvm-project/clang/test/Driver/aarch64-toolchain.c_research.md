# Research: sources/llvm-project/clang/test/Driver/aarch64-toolchain.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-toolchain.c`
Purpose: large bare-metal AArch64 driver regression matrix for linker choice, sysroot inference, runtime/unwind library selection, C vs C++ stdlib wiring, and `-static-pie`. Key configuration is the lit/FileCheck prefix family (`LLD-AARCH64-BAREMETAL`, `CXX-AARCH64-BAREMETAL-LIBCXX`, `AARCH64-BAREMETAL-UNWINDLIB`, etc.) plus `%S/Inputs/basic_aarch64_gcc_tree` and `%S/Inputs/lld`. Integration role: validates how the driver synthesizes `-cc1` include paths, startup objects, linker path, search paths, and grouped libs for `aarch64-none-elf`; risks are high brittleness to argument ordering, runtime naming, GCC tree layout, and sysroot fallback logic. Study note: this is the most complete visible specimen of Clang’s bare-metal driver contract for AArch64.
