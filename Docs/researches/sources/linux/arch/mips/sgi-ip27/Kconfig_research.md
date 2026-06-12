# Research: sources/linux/arch/mips/sgi-ip27/Kconfig

## Purpose
Defines configuration symbols, dependencies, and feature-selection policy for this platform directory. In practice it documents the platform feature matrix through symbols like `SGI_SN_M_MODE`, `SGI_SN_N_MODE`, `MAPPED_KERNEL`, `REPLICATE_KTEXT` and controls which capabilities other MIPS code can assume.

## Important APIs/Data Structures
Important configuration symbols include `SGI_SN_M_MODE`, `SGI_SN_N_MODE`, `MAPPED_KERNEL`, `REPLICATE_KTEXT`. Their dependency and select clauses are the effective API because downstream code tests them to decide which objects, timers, IRQ paths, or console backends are valid.

## Control Flow
The file does not execute at runtime. Its control flow is the Kconfig evaluation order: users or defconfigs pick symbols here, dependencies prune invalid combinations, and `select` clauses pull in lower-level support.

## Dependencies
Direct dependencies include `local platform headers`. It also depends on the wider MIPS Kconfig tree because its symbols are meaningful only when selected by higher-level machine options.

## Integration Points
This file integrates with the rest of the kernel because its symbols gate which directories, timers, IRQ backends, or firmware helpers the architecture build may use.

## Risks
Configuration mistakes here can build a kernel with the wrong hardware assumptions even though compilation succeeds.

## Test/Build Signals
Primary validation is configuration resolution: symbols such as `SGI_SN_M_MODE`, `SGI_SN_N_MODE`, `MAPPED_KERNEL`, `REPLICATE_KTEXT` should appear in defconfig or `oldconfig` output and drive the expected platform selections. There is no standalone runtime test in this file.
