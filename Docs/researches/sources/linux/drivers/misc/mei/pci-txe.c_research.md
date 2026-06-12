# Research: sources/linux/drivers/misc/mei/pci-txe.c

## Purpose
`pci-txe.c` is the PCI driver for Intel Trusted Execution Environment Interface devices on Baytrail and Cherrytrail. It connects TXE-specific hardware registers and aliveness power control to the shared MEI core.

## Important APIs/data structures
The driver matches `mei_txe_pci_tbl`, currently Intel device IDs `0x0F18` and `0x2298`. It uses `struct mei_device` and TXE-specific `struct mei_txe_hw`. `mei_txe_driver` provides PCI probe/remove/shutdown and PM callbacks. Runtime PM overrides native PCI behavior through `mei_txe_set_pm_domain()`.

## Control flow
Probe enables the PCI device, requests/maps the SEC and bridge BARs, configures 36-bit DMA with 32-bit fallback, allocates a TXE MEI device via `mei_txe_dev_init()`, registers it, enables MSI if possible, clears interrupts, requests the appropriate threaded interrupt mode, starts MEI, configures autosuspend, sets a custom PM domain, and puts the device into runtime-idle accounting. Shutdown/remove stop MEI, unset PM domain, disable interrupts, free IRQs, and deregister. Runtime suspend checks idle writes and calls `mei_txe_aliveness_set_sync(dev, 0)` while keeping IRQs on in D0; resume enables interrupts and sets aliveness to 1.

## Dependencies
The file depends on PCI, workqueues, interrupts, runtime PM, PM domains, Linux MEI UAPI, `mei_dev.h`, and TXE hardware support in `hw-txe.h`.

## Integration points
TXE hardware is exposed to the generic MEI core through `mei_txe_dev_init()` and `hw->mem_addr`. Generic lifecycle calls (`mei_register()`, `mei_start()`, `mei_restart()`, `mei_stop()`) and interrupt helpers are shared with other MEI back ends. Runtime PM errors schedule the MEI reset work.

## Risks
DMA mask fallback changes reachable DMA addresses and may expose hardware constraints. Suspend/resume tears down and recreates MSI/IRQ state; failures during resume can leave the registered MEI device unusable. Runtime PM deliberately bypasses native PCI D3 states, so PM-domain setup must remain paired with cleanup.

## Test/build signals
Build requires TXE hardware support and PCI IDs. Runtime signals include probe on Baytrail/Cherrytrail TXE devices, successful IRQ request in MSI and non-MSI modes, MEI startup, aliveness transitions during runtime PM, and suspend/resume recovery through `mei_restart()`.
