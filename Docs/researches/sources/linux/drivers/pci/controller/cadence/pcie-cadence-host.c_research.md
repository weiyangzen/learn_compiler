# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-host.c

## Purpose
This is the legacy Cadence root-complex host implementation. It maps config space through Cadence outbound region 0, initializes root-port identity and BAR layout, configures outbound memory/IO windows, maps inbound DMA ranges, and registers the PCI host bridge.

## Important APIs and Data Structures
`cdns_pci_map_bus()` is the config-space mapper used by `cdns_pcie_host_ops`. Exported APIs are `cdns_pcie_host_bar_ib_config()`, `cdns_pcie_host_init()`, `cdns_pcie_host_link_setup()`, `cdns_pcie_host_disable()`, and `cdns_pcie_host_setup()`. The code uses `struct cdns_pcie_rc` for resource pointers, vendor/device IDs, quirk flags, inbound BAR availability, and the embedded `struct cdns_pcie`.

## Control Flow
Host setup marks the core as RC, reads optional vendor/device IDs, maps `"reg"` and `"cfg"`, starts the link, initializes inbound BAR availability, initializes root-port config and address translation, installs default PCI ops if the wrapper did not provide one, and calls `pci_host_probe()`. Config mapping special-cases root bus devfn 0, rejects other root-bus devices, checks link-up for child buses, clears link-down status, and programs outbound region 0 for Type 0 or Type 1 config cycles. Address translation reserves region 0 for config and assigns subsequent outbound regions to bridge IO/MEM windows, then calls the common DMA-range inbound mapper.

## Dependencies
This file depends on LGA register macros, common host helpers, platform resources named `reg` and `cfg`, Linux PCI host bridge resource windows, OF properties `vendor-id`/`device-id`, and optional Cadence CPU address fixup callbacks.

## Integration Points
Platform wrappers such as generic Cadence platform, TI J721E, and SG2042 call `cdns_pcie_host_setup()` after preparing platform-specific ops and PHY/reset state. `cdns_pcie_host_disable()` is used by remove paths to stop and remove the root bus, deinitialize address translation and root-port config, stop the link, and disable PTM response.

## Risks
Outbound region allocation assumes region 0 is reserved for config and enough remaining regions exist for all bridge windows. Inbound BAR availability must be reset before reinitialization. `cdns_pcie_host_link_setup()` logs link failure but returns success after `cdns_pcie_host_start_link()` failure, preserving historical enumeration behavior but making failures easy to miss. BAR control clearing writes inverted masks, so register semantics must match hardware expectations.

## Test and Build Signals
Build requires `CONFIG_PCIE_CADENCE_HOST`. Runtime signals include root-port config access, child config access through Type 0/Type 1 cycles, memory and IO window access, DMA inbound tests, PTM response bit handling, remove cleanup, and suspend/resume through wrappers.
