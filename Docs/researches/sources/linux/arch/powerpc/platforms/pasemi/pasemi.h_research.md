# Research: sources/linux/arch/powerpc/platforms/pasemi/pasemi.h

## Purpose
Provides the shared interface for PA Semi platform files. It collects the platform’s exported time, PCI, power-save, astate, and controller-operation hooks in one private header.

## Important APIs/Data Structures
Declares `pas_get_boot_time()`, `pas_pci_init()`, `pas_pci_dma_dev_setup()`, `pasemi_pci_getcfgaddr()`, `pasemi_map_registers()`, `idle_spin()`, `idle_doze()`, `check_astate()`, `restore_astate()`, and `pasemi_pci_controller_ops`. It also contains no-op inline fallbacks for astate helpers when CPU frequency support is disabled.

## Control Flow
The header shapes compile-time control flow by letting `setup.c`, `idle.c`, `pci.c`, and other PA Semi files share one declaration source. The inline `check_astate()` fallback intentionally forces power-save code to treat missing cpufreq support as “do not sleep deeply.”

## Dependencies
Depends on matching implementations throughout the PA Semi directory and on `CONFIG_PPC_PASEMI_CPUFREQ` for conditional inline behavior. The declarations also assume PCI and time types are visible to consumers.

## Integration Points
Used across the entire PA Semi platform directory as the internal ABI. It is where board setup, PCI bring-up, and power-save code meet.

## Risks
The inline astate fallback changes runtime behavior in a subtle way, so consumers must understand that `check_astate() > 0` here is a deliberate “block power save” result. As with any private header, declaration drift is the broader maintenance risk.

## Test/Build Signals
Compile-time agreement across the PA Semi sources is the main signal. Builds with and without `CONFIG_PPC_PASEMI_CPUFREQ` validate both the external and inline helper variants.
