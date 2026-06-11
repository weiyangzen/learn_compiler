# Research: sources/llvm-project/clang/test/Driver/baremetal.cpp

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/baremetal.cpp`
- Purpose: large regression suite for bare-metal driver behavior across Arm, AArch64, RISC-V, PPC, and x86 ELF.
- Key coverage: sysroot/runtime include discovery, linker emulation and endianness flags, default C++ library choice, `-nostdlib`/`-nodefaultlibs`/`-nolibc`, `rtlib` selection, profile runtime injection, RISC-V multilib directory selection from `-march/-mabi`, and no-host-include guarantees.
- Dependencies/integration: many synthetic sysroots/resource dirs, `llvm-profdata`, `llvm-ar`, and `FileCheck`.
- Risks/study notes: this file pins a lot of command ordering and path synthesis. It is one of the main external contracts for generic bare-metal toolchains.
