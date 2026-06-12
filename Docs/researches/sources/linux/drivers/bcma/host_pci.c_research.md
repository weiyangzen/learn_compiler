# Research: sources/linux/drivers/bcma/host_pci.c

## Purpose
This file is the BCMA host-bus adapter for BCMA devices discovered behind a conventional PCIe function. It maps BAR windows, implements the `bcma_host_ops` register accessors used by all BCMA cores on that bus, probes/removes the surrounding PCI device, and exposes a few runtime helpers for IRQ routing and power transitions.

## Important APIs/Data Structures
- `bcma_host_pci_read8/16/32`, `write8/16/32`: core register access through the mapped BAR window.
- `bcma_host_pci_switch_core()` and `bcma_host_pci_provide_access_to_core()`: remap BAR0 windows so the shared MMIO aperture points at a chosen core.
- `bcma_host_pci_aread32/awrite32`: wrapper/agent register accesses via the alternate window.
- `static const struct bcma_host_ops bcma_host_pci_ops`: vtable installed on `struct bcma_bus`.
- `bcma_host_pci_probe()` / `bcma_host_pci_remove()`: PCI driver lifecycle.
- Exported runtime helpers `bcma_host_pci_up`, `bcma_host_pci_down`, and `bcma_host_pci_irq_ctl`.

## Control Flow
- Probe allocates a `struct bcma_bus`, enables the PCI function, requests regions, sets bus mastering, clears the RETRY_TIMEOUT byte, rejects legacy PCI (non-PCIe) devices, maps BAR0 with `pci_iomap()`, and populates host-specific fields.
- It then calls `bcma_init_bus()`, scans the bus with `bcma_bus_scan()`, detects whether a `BCMA_CORE_PCIE2` exists, and finally hands the bus to `bcma_bus_register()` for core initialization and child registration.
- Register accesses from higher BCMA layers come back through `bcma_host_pci_ops`. For ChipCommon and PCIe cores, fixed windows are used; all other cores may require a dynamic BAR window switch before I/O.
- Suspend clears `mapped_core` and delegates to `bcma_bus_suspend()`. Resume delegates to `bcma_bus_resume()`.
- Runtime helpers use the detected host generation to call either `bcma_core_pci_up/down()` or `bcma_core_pcie2_up()`, and `bcma_host_pci_irq_ctl()` edits the PCI IRQ mask register so a specific BCMA core is routed or unrouted through the host PCI function.

## Dependencies
- Linux PCI core for enumeration, config accesses, PM hooks, BAR mapping, and region management.
- BCMA core discovery/registration from `main.c` and `scan.c`.
- PCIe generation-specific runtime support from `driver_pci.c` and `driver_pcie2.c`.

## Integration Points
- `bcma_modinit()` in `main.c` conditionally registers this PCI driver via `bcma_host_pci_init()`.
- Every BCMA core on a PCI-hosted bus uses the `bcma_host_pci_ops` function table for MMIO access.
- Exported runtime helpers are intended for internal BCMA drivers that need host-level wake/sleep or interrupt routing.

## Risks
- Access correctness depends on the shared BAR aperture being pointed at the right core; stale `mapped_core` state would target the wrong registers.
- The code explicitly rejects non-PCIe devices, so any future legacy-PCI BCMA host case would need separate handling.
- `bcma_host_pci_irq_ctl()` assumes the hosttype is PCI and that the core index maps directly into the documented IRQ mask layout.

## Test/Build Signals
- Registered as PCI driver `"bcma-pci-bridge"` with a Broadcom-focused device ID table.
- PM support is only compiled with `CONFIG_PM_SLEEP`.
- Working systems should show successful probe, core scan, BCMA bus registration, and stable suspend/resume and per-core interrupt delivery.
