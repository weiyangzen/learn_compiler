# Research: sources/linux/drivers/crypto/ccp/sp-pci.c

## Purpose
Implements PCI discovery and hardware-description binding for AMD Secure Processor devices. It sets up MMIO BARs, MSI-X/MSI interrupts, selects the PSP master device among multiple PCI functions, publishes PSP-related sysfs groups, and maps PCI IDs to CCP/PSP register layouts.

## Important APIs/Data Structures
- `sp_pci_probe()`, `sp_pci_remove()`, `sp_pci_shutdown()`, and PM callbacks are the PCI driver lifecycle hooks.
- `struct sp_pci` stores MSI-X allocation state.
- Large static `pspv*`, `teev*`, `sevv*`, and `pa_v*` tables map hardware generations to register offsets and platform-feature flags.
- `psp_groups` exports PSP firmware and security sysfs attribute groups.

## Control Flow
- Probe allocates `struct sp_device` and `struct sp_pci`, binds the per-ID `sp_dev_vdata`, enables the PCI device, maps BARs, acquires interrupts (preferring MSI-X, falling back to MSI), enables bus mastering, installs master-device callbacks, sets DMA masks, then calls `sp_init()`.
- `sp_get_msix_irqs()` requests up to two vectors and maps them to PSP and CCP, while `sp_get_msi_irq()` collapses both onto the legacy single MSI vector.
- Master selection is deterministic: the lowest PCI domain, bus, slot, then function wins.
- Remove/shutdown tear down the SP device and free interrupts, while PM restore uses `sp_restore()` to restore PSP/TEE state before resuming CCP.

## Dependencies
- Depends on `ccp-dev.h`, `psp-dev.h`, and `hsti.h`, plus the generic SP layer in `sp-dev.h`.
- Uses standard PCI managed-resource helpers and PCI device ID matching.
- Sysfs groups depend on PSP feature support and HSTI integration.

## Integration Points
- This is the main x86 transport for the SP driver stack.
- Supplies `get_psp_master_device`, `set_psp_master_device`, and `clear_psp_master_device` callbacks consumed by the generic SP and PSP layers.
- The static vdata tables are the source of truth for MMIO register offsets used by all PSP child features.

## Risks
- Incorrect PCI ID to vdata mapping would misprogram MMIO offsets and break entire feature stacks in ways that may look like firmware failure.
- Sysfs visibility checks read registers directly and treat `0xffffffff` as forbidden access; firmware or BIOS access filtering can therefore hide attributes.
- Interrupt fallback behavior changes queueing/dispatch semantics and should be considered a compatibility surface.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(pci, ...)` and the extensive PM ops indicate this is intended for broad hardware coverage and sleep-state handling.
- Runtime testing should include at least one MSI-X-capable system, one MSI fallback scenario, multi-device master election, and sysfs attribute visibility.
