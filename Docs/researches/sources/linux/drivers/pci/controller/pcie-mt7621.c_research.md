# Research: sources/linux/drivers/pci/controller/pcie-mt7621.c

## Purpose
This file implements the built-in MediaTek/Ralink MT7621 PCIe host controller driver. It parses up to three PCIe ports from device tree, manages port clocks, PHYs, reset controls and optional reset GPIOs, detects link presence, configures bridge windows and root-port registers, and registers a PCI host bridge using indirect config-space access.

## Important APIs/Data Structures
`struct mt7621_pcie` holds global controller state: device, shared MMIO base, port list, and whether reset lines are inverted for an E2 SoC revision quirk. `struct mt7621_pcie_port` holds per-port MMIO base, list link, clock, PHY, reset control, optional GPIO reset, slot number, and enabled state. `mt7621_pcie_ops` supplies PCI config access through `RALINK_PCI_CONFIG_ADDR`/`RALINK_PCI_CONFIG_DATA`.

## Control Flow
Probe allocates a host bridge, detects the MT7621 E2 inverted-reset quirk with `soc_device_match()`, parses DT resources and child port nodes, initializes ports, enables active ports, and calls `pci_host_probe()`. Parsing maps the shared controller resource and each port resource, obtains the child clock, reset, slot-specific PHY, and optional reset GPIO.

Port initialization asserts endpoint and RC resets, deasserts RC reset, initializes/powers PHYs for most ports, waits, deasserts endpoint reset GPIOs, then checks link status. Ports without cards are disabled and reset; if port 1 and port 0 are both down, port 0 PHY may be powered off. Enabling ports programs MEM/IO windows, enables port interrupt bits, prepares port clocks, maps a 2 GiB DDR BAR, sets bridge class/revision, and adjusts FTS. Removal releases explicit reset-control references.

## Dependencies
The file depends on OF child parsing, platform resources, clocks, PHYs, reset framework, optional GPIO descriptors, SoC device revision matching, PCI host bridge APIs, and shared PCI helpers in `../pci.h`.

## Integration Points
The compatible string is `mediatek,mt7621-pci`. Child nodes provide PCI devfn/slot identity. Platform resources are indexed with resource 0 for shared registers and slot+1 for per-port registers. Host bridge IO resources supply the IO base programmed into `RALINK_PCI_IOBASE`. Reset polarity depends on SoC revision `mt7621` `E2`.

## Risks
The reset polarity inversion quirk changes assert/deassert semantics globally, so incorrect SoC revision data can hold ports in reset. Port 1 is treated specially during initialization, which makes behavior dependent on MT7621 hardware topology. Config cycles are generated for any bus/devfn without explicit link checks in `map_bus`; failures rely on earlier disabled-port pruning. The probe returns success when no endpoints are connected, leaving no PCI host registered but no hard error.

## Test/Build Signals
Build requires PCI, OF, platform, clock, reset, PHY, GPIO, and SoC device support. Runtime messages include parsing failures, PHY/clock/reset acquisition errors, `pcie%d no card, disable it`, `PCIE%d enabled`, and `nothing connected in virtual bridges`. Tests should cover all three port slots, E2 and non-E2 reset polarity, absent endpoints, optional GPIO resets, and config-space reads after host registration.
