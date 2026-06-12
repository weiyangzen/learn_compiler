# Research: sources/linux/drivers/ssb/pcihost_wrapper.c

## Purpose
Provides the PCI host-device wrapper used by external PCI drivers that want to expose a PCI device as an SSB bus. It owns PCI enablement, region reservation, SSB bus allocation/registration, removal, and sleep/resume integration.

## Important APIs/Data Structures
`ssb_pcihost_register()` mutates a caller-provided `struct pci_driver` by installing wrapper probe/remove callbacks and optional PM ops before calling `pci_register_driver()`. `ssb_pcihost_probe()` allocates `struct ssb_bus`, enables the `struct pci_dev`, requests BAR regions, disables PCI retry timeout bits, and calls `ssb_bus_pcibus_register()`. `ssb_pcihost_remove()` reverses registration and PCI resource ownership.

## Control Flow
Registration installs callbacks. Probe allocates the SSB bus, enables PCI, reserves regions, sets bus mastering, applies the retry-timeout workaround, registers the SSB PCI bus, and stores it in PCI drvdata. Error labels unwind in reverse order. Suspend calls `ssb_bus_suspend()`, saves PCI state, disables the device, propagates wakeup-path state, and prepares sleep; resume restores PCI state and resumes the SSB bus.

## Dependencies
Depends on the PCI core, Linux PM sleep support when enabled, SSB core registration helpers, and dynamic allocation via `kzalloc_obj()`/`kfree()`. The exported API is only meaningful for PCI-host SSB users.

## Integration Points
The file is the bridge between a normal `pci_driver` and the SSB bus core. Downstream SSB child drivers see a registered `struct ssb_bus`; upstream PCI code sees an ordinary registered PCI driver.

## Risks
The wrapper overwrites caller-supplied `probe`, `remove`, and PM callbacks, so users cannot combine custom callbacks with this API without an outer layer. PCI retry-timeout manipulation touches config offset `0x40` directly. Resume failure after `pci_enable_device()` can leave PCI state partially restored.

## Test/Build Signals
No local build was run for this research note. Build signals are the Kconfig/Makefile selection path for `sources/linux/drivers/ssb/pcihost_wrapper.c`, successful compilation under the relevant config, and runtime probe logs from the bus/device registration path.
