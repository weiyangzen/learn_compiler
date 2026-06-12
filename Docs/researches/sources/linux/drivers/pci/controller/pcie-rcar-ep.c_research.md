# Research: sources/linux/drivers/pci/controller/pcie-rcar-ep.c

## Purpose
This file implements the Renesas R-Car PCIe endpoint controller driver. It exposes R-Car PCIe hardware through the Linux PCI EPC framework so endpoint functions can program headers, BARs, outbound mappings, MSI/INTx interrupts, and start/stop link participation.

## Important APIs/Data Structures
`struct rcar_pcie_endpoint` wraps common `struct rcar_pcie` state and adds outbound memory windows, mapped outbound addresses, BAR-to-inbound-window mapping, inbound window bitmap, maximum functions, and window counts. The EPC operations table `rcar_pcie_epc_ops` implements header writing, BAR setup/clear, MSI setup/query, outbound address map/unmap, IRQ raise, start/stop, and feature reporting. `rcar_pcie_epc_features` advertises MSI capability and fixed 64-bit BARs at BAR0, BAR2, and BAR4.

## Control Flow
Probe allocates endpoint state, enables runtime PM, maps controller registers, parses outbound memory resources named `memory0` through `memoryN`, clamps `max-functions`, allocates inbound and outbound tracking arrays, creates the EPC device, initializes endpoint hardware defaults, initializes multi-window EPC memory, and notifies the EPC core that initialization is complete.

Hardware init sets endpoint mode, programs PCIe capability/header defaults, limits payload/read request sizes to 128 bytes, sets target link speed to 5.0 GT/s, configures completion timeout, terminates the capability list, and flushes writes. BAR setup allocates a free inbound ATU pair, rounds/alignment-limits size, programs inbound address translation, and waits for PHY readiness. Outbound map waits for data link, finds the matching physical outbound window, programs outbound translation, and records the mapping. IRQ raise dispatches to INTx or MSI helpers. Start writes MAC/control values; stop disables the controller.

## Dependencies
The file depends on platform resources, OF address parsing, runtime PM, the PCI endpoint controller framework, and shared R-Car PCIe helpers from `pcie-rcar.h` such as register access, inbound/outbound translation, PHY-ready wait, and data-link wait.

## Integration Points
Compatible strings are `renesas,r8a774c0-pcie-ep` and `renesas,rcar-gen3-pcie-ep`. Platform resources must include the controller register resource and all outbound memory windows named `memory%u` up to `RCAR_PCI_MAX_RESOURCES`. The driver integrates with endpoint function drivers through generic EPC callbacks; endpoint functions call these operations to expose BARs, map host memory, and raise interrupts.

## Risks
`rcar_pcie_ep_get_pdata()` calls `rcar_pcie_parse_outbound_ranges()` but does not check its return value, so missing outbound windows may not abort probe immediately. BAR setup reserves two inbound windows for every 64-bit BAR and requires enough free ATU entries. `clear_bar()` calls `rcar_pcie_set_inbound()` with `bar` rather than the recorded `atu_index`, which is a point to verify against helper semantics. INTx cannot be asserted while MSI is enabled or INTx is disabled. Outbound mapping requires the exact physical address of a declared outbound window.

## Test/Build Signals
Build requires PCI endpoint controller support, OF/platform, runtime PM, and the shared R-Car PCIe code. Runtime signals include failures to request outbound memory regions, create the EPC device, initialize EPC memory, allocate inbound windows, wait for PHY/data link, and map outbound windows. Validation should use an endpoint function driver to exercise header programming, fixed 64-bit BARs, MSI count setup/get, INTx/MSI raising, outbound map/unmap, and start/stop behavior.
