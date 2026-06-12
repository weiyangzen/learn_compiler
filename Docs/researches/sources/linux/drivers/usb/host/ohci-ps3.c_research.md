# Research: sources/linux/drivers/usb/host/ohci-ps3.c

## Purpose
`ohci-ps3.c` is PS3 system-bus glue for the OHCI controller behind the PS3 hypervisor interfaces. It opens hypervisor devices, creates DMA/MMIO/IRQ resources, applies PS3-specific OHCI quirks, and registers a `ps3_system_bus_driver`.

## Important APIs/data structures
- `ps3_ohci_hc_driver` defines a complete HCD driver using shared OHCI callbacks plus PS3 reset/start hooks.
- `ps3_ohci_hc_reset()` sets `OHCI_QUIRK_BE_MMIO`, initializes HCD state, and calls `ohci_init()`.
- `ps3_ohci_hc_start()` preprograms root-hub descriptor registers for the Spider southbridge before `ohci_run()`.
- `ps3_ohci_driver_register()` gates registration on `FW_FEATURE_PS3_LV1`.

## Control flow
Probe checks USB disablement, opens the PS3 hypervisor device, creates DMA and MMIO regions, sets up an I/O IRQ, sets a 32-bit DMA mask, creates the HCD, reserves and maps MMIO, stores driver data, and calls `usb_add_hcd()`. Remove shuts down the HCD, removes it, unmaps/releases MMIO, destroys IRQ, frees DMA/MMIO hypervisor regions, and closes the hypervisor device. Shutdown reuses remove.

## Dependencies
Depends on PS3 firmware/system-bus APIs, hypervisor DMA/MMIO region management, PS3 IRQ setup, shared OHCI internals, and big-endian MMIO support.

## Integration points
Conditionally included and registered by `ohci-hcd.c` when `CONFIG_PPC_PS3` is enabled. The PS3 driver uses the same URB, hub, queue, PM, and interrupt logic as the generic OHCI core after bus resources are established.

## Risks
Resource setup has many ordered failure labels; leaks or double frees are possible if ordering changes. `BUG_ON()` is used in error handling for unexpected DMA region state and remove invariants. Requesting the memory region only logs failure and continues. Root-hub descriptor preprogramming is hardware-specific and must precede `ohci_run()`.

## Test/build signals
Build with PS3 firmware/system-bus support. Runtime signals include successful hypervisor open, DMA/MMIO/IRQ creation, endian-correct MMIO, root-hub power reporting, enumeration on PS3 hardware, and clean remove/shutdown releasing all PS3 resources.
