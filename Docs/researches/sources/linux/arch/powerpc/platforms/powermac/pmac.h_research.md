# Research: sources/linux/arch/powerpc/platforms/powermac/pmac.h

## Purpose
This header is the local cross-file interface for the PowerMac platform directory. It collects the machine-global exports that `setup.c` and sibling source files need in order to wire timekeeping, PCI, NVRAM, SMP, power, and interrupt support together.

## Important APIs and Data Structures
- Global platform state declarations such as `pmac_newworld` and `psurge_secondary_virq`.
- Boot and time hooks: `pmac_time_init`, `pmac_get_boot_time`, `pmac_get_rtc_time`, `pmac_set_rtc_time`, `pmac_read_rtc_time`, `pmac_calibrate_decr`.
- PCI hooks: `pmac_pci_init`, `pmac_pci_irq_fixup`, `pmac_pcibios_after_init`, `pmac_setup_pci_dma`, `pmac_check_ht_link`, and `pmac_pci_controller_ops`.
- NVRAM hooks: `pmac_nvram_init`, `pmac_nvram_update`, `pmac_nvram_read_byte`, `pmac_nvram_write_byte`.
- SMP and low-level power symbols: `pmac_setup_smp`, `g5_phy_disable_cpu1`, `low_cpu_offline_self`.
- Interrupt setup entry point: `pmac_pic_init`.

## Control Flow
The header itself has no runtime logic; its role is to define the contract among the PowerMac implementation files. `setup.c` is the main orchestrator and pulls in these declarations to sequence machine initialization, while implementation files expose concrete entry points declared here.

## Dependencies
- Includes Linux PCI and IRQ declarations plus `asm/pmac_feature.h`, so it sits on top of both generic kernel infrastructure and PowerMac-specific selector definitions.
- Depends on external definitions in other PowerMac source files matching the declared signatures.

## Integration Points
- Included directly by multiple platform source files in this directory.
- Serves as the local declaration point for symbols that are later assigned into `ppc_md` or invoked from machine init paths.
- Exposes `low_cpu_offline_self`, linking the C-side platform code to the assembly sleep/offline path.

## Risks
- Because this is the shared declaration surface, stale prototypes here can cause silent call mismatches or link failures across the platform directory.
- The header mixes arch- and machine-specific interfaces, so refactors need coordinated updates across many files.

## Test/Build Signals
- Header drift is caught primarily at compile or link time.
- The breadth of declared entry points means most PowerMac machine-boot builds will include it indirectly, so breakage tends to surface quickly.
- There are no standalone tests; correctness is inferred from successful integration of the referenced subsystems.
