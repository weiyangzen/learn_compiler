# Research: sources/linux/arch/powerpc/kernel/msi.c

## Purpose
Supplies the minimal PowerPC architecture hooks for PCI MSI setup and teardown by delegating to the active PCI host bridge’s controller operations.

## Important APIs/Data Structures
The only exported hooks are `arch_setup_msi_irqs` and `arch_teardown_msi_irqs`. The key data structure is the host bridge `struct pci_controller`, reached through `pci_bus_to_host(dev->bus)`, and specifically its `controller_ops.setup_msi_irqs` and `controller_ops.teardown_msi_irqs` callbacks.

## Control Flow
`arch_setup_msi_irqs` looks up the PHB for the device, checks whether the host bridge exposes both MSI callbacks, rejects unsupported multiple-vector classic MSI requests, and otherwise forwards the request unchanged. `arch_teardown_msi_irqs` repeats the PHB lookup and conditionally calls the teardown callback because teardown can be invoked even when setup previously returned `-ENOSYS`.

## Dependencies
Depends on generic PCI/MSI infrastructure plus the PowerPC PCI host bridge abstraction in `asm/machdep.h`. The implementation is intentionally thin and assumes the real hardware-specific behavior lives in PHB controller ops.

## Integration Points
Integrates with the generic PCI subsystem’s arch MSI hooks and with platform-specific PCI host bridge drivers that actually allocate, program, and free MSI state.

## Risks
This layer mostly forwards errors, but its policy decision that PowerPC does not support multiple-vector classic MSI (`PCI_CAP_ID_MSI` with `nvec > 1`) is user-visible and can affect driver fallback paths. Misconfigured or absent PHB callbacks simply disable MSI support at runtime.

## Test/Build Signals
Build-time activation follows generic MSI and PCI support. Runtime signals include `-ENOSYS` when the platform does not provide MSI callbacks and successful interrupt delivery when PHB callbacks are implemented. Failures usually appear as drivers falling back to legacy INTx or refusing to enable MSI.
