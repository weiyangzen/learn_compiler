# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_bus_pci.c

## Purpose
`ionic_bus_pci.c` is the PCI backend for the Ionic Ethernet driver. It owns PCI ID matching, BAR mapping, IRQ vector services, probe/remove, SR-IOV VF allocation, PCI reset/error recovery, and PCI driver registration.

## Important APIs/Data Structures
The PCI ID table binds Pensando Ionic PF and VF device IDs. Bus service functions implement `ionic_bus_get_irq()`, `ionic_bus_info()`, `ionic_bus_alloc_irq_vectors()`, `ionic_bus_free_irq_vectors()`, `ionic_bus_map_dbpage()`, and `ionic_bus_unmap_dbpage()`. Probe/remove paths are `ionic_probe()` and `ionic_remove()`. Setup helpers include `ionic_map_bars()`, `ionic_unmap_bars()`, `ionic_setup_one()`, and `ionic_clear_pci()`. SR-IOV paths use `ionic_vf_alloc()`, `ionic_vf_dealloc_locked()`, `ionic_vf_dealloc()`, and `ionic_sriov_configure()`. Reset/error handlers include `ionic_reset_prepare()`, `ionic_reset_done()`, `ionic_pci_error_detected()`, and `ionic_pci_error_resume()`.

## Control Flow
Probe allocates `struct ionic` through devlink, stores PCI/device pointers, initializes the devcmd mutex, sets a 64-bit DMA mask, applies a PPC64 MSI address mask workaround, performs PCI setup and firmware/device/port initialization through `ionic_setup_one()`, sizes and allocates a LIF, initializes and registers it, handles already-enabled VFs, registers devlink, registers the netdev/LIF, creates any auxiliary RDMA device, starts the watchdog timer, and queues the doorbell workaround if needed.

`ionic_setup_one()` creates debugfs device state, enables PCI memory, requests regions, maps BAR0 and records other memory BARs, calls device setup, sets bus mastering, identifies and initializes device and port state, and maps CMB if available. Remove stops watchdog and deferred work, handles firmware-reset flags, cancels doorbell work, unregisters auxiliary/devlink/LIF resources, deinitializes and frees the LIF, frees IRQ vectors, resets port and device, tears down device state, clears PCI mappings, removes debugfs, destroys the devcmd mutex, and frees devlink state.

SR-IOV configure enables PCI SR-IOV, maps per-VF stats buffers, informs firmware of stats addresses, and reverses all state on disable. PCI reset prepare tears down active LIF queues and hardware state while marking firmware reset; reset done re-runs setup, restores debugfs sizing/LIF entries, restarts the LIF, and restarts the watchdog.

## Dependencies
The file depends on Linux PCI, netdevice/etherdevice, DMA mapping, SR-IOV, PCI error handling, MSI-X, and Ionic modules for core state, bus declarations, LIF lifecycle, auxiliary bus, debugfs, devlink, device setup, firmware, and VF configuration commands.

## Integration Points
It implements the bus API declared in `ionic_bus.h` and is included in the `ionic` module by the Ionic Makefile. It is the top-level path that ties PCI enumeration to devlink, netdev registration, debugfs hierarchy, auxiliary RDMA exposure, VF state, firmware commands, and queue/interrupt resources.

## Risks
Probe has many staged resources; unwind order must match allocation order to avoid leaked BAR mappings, IRQ vectors, LIFs, VFs, or devlink ports. VF stats DMA buffers are passed to firmware and must be cleared before unmap/free. Reset paths must coordinate with firmware-down state and queue locks so NAPI/admin operations do not run on unmapped BARs. `ionic_map_bars()` maps only the first discovered memory BAR and records later BAR metadata, so BAR ordering assumptions are important for doorbell/CMB indices. Remove assumes `ionic` is valid and sufficiently initialized.

## Test/Build Signals
Build signals include PCI IDs, error handler, and bus API symbols linking into `ionic.o`. Runtime validation should cover PF and VF probe, module unload after failed and successful probe, MSI-X allocation/free, BAR mapping, SR-IOV enable/disable with VF stats, PCI FLR/AER recovery, devlink and netdev registration order, auxiliary device teardown, and watchdog/doorbell work cancellation.
