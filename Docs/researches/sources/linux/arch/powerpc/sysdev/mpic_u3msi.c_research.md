# Research: sources/linux/arch/powerpc/sysdev/mpic_u3msi.c

## Purpose
Implements MSI setup and teardown for Apple U3/U4 systems backed by an MPIC, including discovery of the "magic" MSI target address and dynamic mapping of MSI descriptors onto MPIC hardware IRQs.

## Important APIs/Data Structures
The primary API is `mpic_u3msi_init(struct mpic *mpic)`. Important helpers are `u3msi_setup_msi_irqs()`, `u3msi_teardown_msi_irqs()`, `find_ht_magic_addr()`, and `find_u4_magic_addr()`. State is centered on the global `msi_mpic` pointer and the custom `irq_chip` `mpic_u3msi_chip`.

## Control Flow
`mpic_u3msi_init()` first initializes the MSI bitmap allocator, stores the MPIC singleton, and then installs setup/teardown callbacks into every PCI host bridge on `hose_list`. When a device requests MSIs, `u3msi_setup_msi_irqs()` verifies that either a HyperTransport or U4-specific target address exists, allocates one hardware IRQ per MSI descriptor from the bitmap, derives the target address, creates an IRQ mapping in the MPIC domain, binds the MSI descriptor and chip, programs edge-rising semantics, and writes the MSI message to the device. Teardown reverses that work and releases the bitmap slots.

## Dependencies
Depends on the generic MPIC MSI allocator, PCI MSI descriptor iteration, MPIC IRQ-domain mapping, HyperTransport capability parsing, and the host-bridge list exported by PowerPC PCI code.

## Integration Points
This file is the MPIC-to-PCI glue for Apple U3/U4 style MSI routing. It plugs into host bridge controller ops so generic PCI MSI setup flows can use MPIC-backed interrupts transparently.

## Risks
The code relies on global singleton state and assumes only one active MPIC MSI provider. The U4 path uses a hardware workaround encoded directly in the target address calculation and is fragile by design. Partial allocation failure can leave already-associated MSI descriptors that later teardown must clean up correctly.

## Test/Build Signals
There are no file-local tests. Runtime signals are successful registration of host bridge MSI callbacks and working MSI delivery for PCI devices on U3/U4 systems.
