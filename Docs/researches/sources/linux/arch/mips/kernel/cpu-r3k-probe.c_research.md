# Research: sources/linux/arch/mips/kernel/cpu-r3k-probe.c

## Purpose
Implements the simpler CPU capability probe path for R2000/R3000-class systems that use the older R3K TLB/cache model rather than the later config-register decode path.

## Important APIs/Data Structures
Important functions are `check_bugs32`, `cpu_has_confreg`, `cpu_probe`, and `cpu_report`, plus exported globals `elf_hwcap`, `__cpu_name`, `__elf_platform`, and `__elf_base_platform`.

## Control Flow
The probe sets conservative defaults, reads PRID, distinguishes R2000, R3000, R3000A, and R3081 by revision and cache-configuration behavior, sets option bits and TLB size accordingly, enables or suppresses FPU support, fixes the virtual-address width at 31 bits, and reserves early exception space.

## Dependencies
Depends on older CPU/FPU feature helpers, R3K cache-size probing, exception-space reservation, and basic MIPS CPU identification macros.

## Integration Points
Selected by the architecture Makefile when `CONFIG_CPU_R3K_TLB` is enabled, this file provides the CPU-info contract consumed by the rest of the kernel on very old MIPS cores.

## Risks
The path is smaller than `cpu-probe.c` but still critical. Misidentifying an R3000A-style core can lead to wrong cache/TLB assumptions, and there is little hardware feature redundancy on these older CPUs.

## Test/Build Signals
Build signal is successful selection in R3K configurations. Runtime confidence comes from boot CPU report output and correct operation of very old MIPS systems with R2K/R3K-class processors.
