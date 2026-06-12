# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-host-hpa.c

## Purpose
This file implements the Cadence High Performance Architecture root-complex host setup. It mirrors the legacy Cadence host flow but uses HPA register banks and HPA address translation formats.

## Important APIs and Data Structures
`cdns_pci_hpa_map_bus()` is the HPA config-space `map_bus` callback. `cdns_pcie_hpa_host_ops` is the PCI ops table. Static helpers configure PTM response, inbound BARs, root-port identity/class/command, config-space outbound region 0, memory/IO/message outbound windows, and final host probe. It uses `struct cdns_pcie_rc` fields `ecam_supported`, `no_inbound_map`, `cfg_base`, `cfg_res`, `vendor_id`, `device_id`, and `avail_ib_bar`.

## Control Flow
Config access maps root-bus devfn 0 directly to controller registers and maps child accesses through outbound region 0, dynamically changing bus/devfn and Type 0 versus Type 1 descriptor fields. Host setup maps `"reg"` and `"cfg"` if a glue layer has not already supplied them, clears EROM BAR aperture, starts the link, marks inbound BARs available, initializes root port and address translation, installs HPA PCI ops when needed, and calls `pci_host_probe()`. Address translation reserves region 0 for config when ECAM is not supported, optionally reserves a normal-message outbound region, maps bridge windows, and then maps DMA ranges unless `no_inbound_map` is set.

## Dependencies
The file depends on HPA register macros, common Cadence host helpers, Linux PCI host bridge resource lists, platform named resources, and HPA core helpers in `pcie-cadence-hpa.c`.

## Integration Points
Sky1 calls this path with ECAM already mapped, a message resource, register offsets, and `no_inbound_map`. Other HPA platform wrappers can call it with conventional `"reg"`/`"cfg"` resources. It plugs into Linux PCI enumeration through `pci_host_probe()`.

## Risks
HPA register bank offsets must be correct or all register accesses target the wrong aperture. Region numbering is sensitive when config and message regions are optional. `RP_NO_BAR` is converted to BAR0 in the HPA LM BAR config path, so inbound-map semantics differ from LGA. ECAM-supported glue must supply coherent `cfg_base`, `cfg_res`, bridge ops, and sysdata.

## Test and Build Signals
Build requires Cadence host and HPA code. Tests should cover non-ECAM config cycles, ECAM glue such as Sky1, message-resource outbound mapping, `no_inbound_map`, DMA-range inbound windows, and link-up timeout behavior.
