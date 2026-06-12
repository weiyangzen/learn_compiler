# Research: sources/linux/arch/mips/include/uapi/asm/hwcap.h

## Purpose
Defines the userspace hardware-capability bit assignments reported for MIPS CPUs. It is the contract between kernel feature discovery and ELF/libc capability dispatch.

## Important APIs/Data Structures
Prominent macros/constants: `HWCAP_MIPS_R6`, `HWCAP_MIPS_MSA`, `HWCAP_MIPS_CRC32`, `HWCAP_MIPS_MIPS16`, `HWCAP_MIPS_MDMX`, `HWCAP_MIPS_MIPS3D`, `HWCAP_MIPS_SMARTMIPS`, `HWCAP_MIPS_DSP`, `HWCAP_MIPS_DSP2`, `HWCAP_MIPS_DSP3`, `HWCAP_MIPS_MIPS16E2`, `HWCAP_LOONGSON_MMI`.

## Control Flow
Constant definitions only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by ELF auxv consumers and userspace dispatch libraries that inspect `AT_HWCAP`.

## Risks
Feature-bit mismatches lead to userspace enabling instructions or code paths the CPU cannot actually support.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
