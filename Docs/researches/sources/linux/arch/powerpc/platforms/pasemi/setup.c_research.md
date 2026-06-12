# Research: sources/linux/arch/powerpc/platforms/pasemi/setup.c

## Purpose
Defines the PA Semi machine descriptor and orchestrates board-wide boot, interrupt setup, MCE register collection, restart, optional Nemo southbridge integration, and early IOMMU bring-up. It is the platform’s primary control file.

## Important APIs/Data Structures
Implements `pas_restart()`, `pas_shutdown()`, `pas_setup_arch()`, `pas_setup_mce_regs()`, `pas_init_IRQ()`, `pas_machine_check_handler()`, `pas_probe()`, and `define_machine(pasemi)`. Important state includes the mapped `reset_reg`, a table of `mce_regs`, `nmi_virq`, and an SMP ops table with custom timebase sharing.

## Control Flow
Probe performs platform publication, optional Nemo naming/power-off adjustments, and early IOMMU setup before accepting the machine. Later setup remaps the reset register and installs SMP callbacks, IRQ initialization discovers and configures the MPIC plus optional Nemo GPIO/8259 cascade pieces, and the machine-check handler dumps or inspects many platform-specific status registers before deciding recoverability.

## Dependencies
Depends on PA Semi PCI helpers, MPIC, IOMMU, OF child population, optional Nemo southbridge/RTC support, SMP generic helpers, and debug/MMU facilities. It also consumes declarations from `pasemi.h` and interacts with optional MSI and MDIO support through the wider platform.

## Integration Points
Acts as the center of the PA Semi directory: it calls `pas_pci_init()`, `iommu_init_early_pasemi()`, and platform-publication helpers, installs machine hooks consumed by the generic PowerPC architecture, and coordinates board-specific exceptions like Nemo. The MCE register capture also ties platform PCI config windows to error reporting paths.

## Risks
This file spans many unrelated responsibilities, so regressions can manifest in boot, IRQs, reset, or machine-check handling. The machine-check dump path is especially invasive because it touches many MMIO/config registers during an already exceptional condition.

## Test/Build Signals
Build signal is successful registration of the PA Semi machine descriptor and linkage with IRQ, PCI, and IOMMU support. Runtime signal is proper platform naming, MPIC bring-up, PCI discovery, machine-check diagnostics, reset behavior, and early IOMMU initialization on PA Semi hardware and Nemo variants.
