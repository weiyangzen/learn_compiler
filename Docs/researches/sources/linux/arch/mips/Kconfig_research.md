# Research: sources/linux/arch/mips/Kconfig

## Purpose
This is the master Kconfig for the MIPS architecture. It defines the architecture capability symbol set, the machine-selection menu, CPU and ABI choices, memory and SMP policy, timer frequency options, bus support, device-tree handling, and power-management hooks.

## Important APIs/Data Structures
The major configuration surfaces are `config MIPS`, the `System type` choice, machine family symbols such as `MIPS_ALCHEMY`, CPU family and ISA revision symbols, endian and `32BIT`/`64BIT` choices, and architecture helper symbols like `SYS_SUPPORTS_*`, `CPU_SUPPORTS_*`, `USE_OF`, `RELOCATABLE`, and `RANDOMIZE_BASE`.
The file also `source`s subordinate menus including `arch/mips/alchemy/Kconfig`, other platform Kconfigs, `kernel/power/Kconfig`, `drivers/cpufreq/Kconfig`, `drivers/cpuidle/Kconfig`, `arch/mips/kvm/Kconfig`, and `arch/mips/vdso/Kconfig`.

## Control Flow
The file starts by defining the root `MIPS` symbol and selecting generic kernel capabilities. It then enters the machine-selection choice, where selecting a platform such as `MIPS_ALCHEMY` pulls in board-family requirements and subordinate Kconfigs. After machine selection it defines architecture-wide capability booleans, endian and word-size choices, CPU-family choices, workaround toggles, memory-model and relocation options, SMP and timer configuration, device-tree and command-line behavior, bus menus, compat ABI options, and finally power-management and virtualization menus.

## Dependencies
This file depends on compiler capability probes, many hidden capability symbols, and subordinate Kconfig files across the tree. Several options are tightly coupled to the MIPS `Makefile` through ABI, endianness, CPU, workaround, and relocatable-kernel flags.

## Integration Points
It drives almost every MIPS build decision. For this subset, `MIPS_ALCHEMY` selects `COMMON_CLK`, `GPIOLIB`, `DMA_NONCOHERENT`, and the subordinate `arch/mips/alchemy/Kconfig`, which in turn controls the Alchemy board objects and common support code.

## Risks
The file is heavily `select`-driven, so hidden capability coupling is easy to miss. Invalid combinations can surface late as build failures, especially around ABI/linker support, relocation, endian mode, or CPU feature selections. Because subordinate Kconfigs are sourced centrally, refactors can break unrelated platforms if symbol contracts drift.

## Test/Build Signals
The strongest signals are Kconfig menu visibility, compiler probe symbols such as `ARCH_CC_CAN_LINK_*`, and whether the chosen platform causes the expected sub-Kconfigs and build directories to activate. Options like `RELOCATABLE`, `RANDOMIZE_BASE`, `USE_OF`, and `SMP` materially change later build and boot behavior.
