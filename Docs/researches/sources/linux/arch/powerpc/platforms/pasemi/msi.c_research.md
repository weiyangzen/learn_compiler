# Research: sources/linux/arch/powerpc/platforms/pasemi/msi.c

## Purpose
Implements MSI support for PA Semi systems by binding PCI MSI allocation to the platform MPIC. It provides the host-bridge callbacks that turn MSI requests into MPIC-backed Linux IRQs.

## Important APIs/Data Structures
Defines the `mpic_pasemi_msi_chip`, `pasemi_msi_setup_msi_irqs()`, `pasemi_msi_teardown_msi_irqs()`, and `mpic_pasemi_msi_init()`. It uses the MPIC MSI bitmap allocator and keeps a single global `msi_mpic` pointer for the active controller.

## Control Flow
Initialization verifies the MPIC device-tree compatibility, initializes the bitmap allocator, and installs MSI setup/teardown callbacks into every PCI host bridge controller. When devices request MSI vectors, the setup path allocates hwirq chunks in groups of 16, creates virqs in the MPIC domain, programs the vector and MSI message, and associates descriptors; teardown frees that mapping and bitmap space.

## Dependencies
Depends on MPIC internals, the generic MSI framework, irqdomain mappings, and the hose list of PCI controllers. It is only built when PCI MSI support is enabled.

## Integration Points
Hooks directly into the PA Semi host bridges by mutating `controller_ops` during MPIC setup. Downstream PCI device drivers then use standard MSI APIs without knowing about the PA Semi-specific MPIC plumbing.

## Risks
The fixed 16-vector allocation chunk is a policy choice tied to affinity grouping and can waste scarce MSI space or constrain devices needing unusual vector counts. Because one global `msi_mpic` owns allocation, multi-controller assumptions would be fragile if the platform evolved.

## Test/Build Signals
Build signal is successful inclusion when `CONFIG_PCI_MSI` is enabled. Runtime signal is that MSI-capable PCI devices obtain working interrupts, with clean setup and teardown and no bitmap exhaustion surprises beyond the expected platform limits.
