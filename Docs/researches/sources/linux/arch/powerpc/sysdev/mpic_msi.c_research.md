# Research: sources/linux/arch/powerpc/sysdev/mpic_msi.c

## Purpose
Provides MSI allocator setup helpers for MPIC-based platforms, including generic bitmap initialization and a special reservation scheme for U3/U4 hardware interrupt numbers.

## Important APIs/Data Structures
The two main functions are `mpic_msi_reserve_hwirq()` and `mpic_msi_init_allocator()`. When `CONFIG_MPIC_U3_HT_IRQS` is enabled, `mpic_msi_reserve_u3_hwirqs()` is also significant. The central data structure is the `msi_bitmap` embedded in `struct mpic`.

## Control Flow
`mpic_msi_init_allocator()` allocates the bitmap for all MPIC sources, then tries to reserve interrupt ranges based on the device tree. If the DT does not provide `msi-available-ranges` and the controller advertises `MPIC_U3_HT_IRQS`, it falls back to the U3-specific reservation routine, which marks known-reserved HW ranges and then walks every OF node's IRQ specifiers to reserve already-used hardware IRQ numbers.

## Dependencies
Depends on the generic MSI bitmap helper in `msi_bitmap.c`, OF IRQ parsing, IRQ-domain translation operations from the MPIC host domain, and MPIC-specific flags and structures.

## Integration Points
This file is called from the main MPIC initialization flow and from U3 MSI setup code to ensure MSI hardware IRQ allocation does not conflict with statically assigned or reserved interrupt sources.

## Risks
The fallback U3 reservation path is heuristic and explicitly "guessing" allocator state when DT lacks authoritative ranges. If translation ops or DT interrupt descriptions are incomplete, the bitmap can reserve the wrong space or miss collisions.

## Test/Build Signals
The file has no standalone tests. Success is observed indirectly through successful bitmap allocation and later MSI IRQ setup on MPIC-based PCI hosts.
