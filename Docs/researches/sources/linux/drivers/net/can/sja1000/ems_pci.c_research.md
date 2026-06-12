# Research: sources/linux/drivers/net/can/sja1000/ems_pci.c

## Purpose
This file implements the EMS CPC-PCI, CPC-PCIe, and CPC-104P SJA1000 adapter driver. It detects board revisions using different PCI bridge layouts, maps CAN channel registers, and registers each detected SJA1000 controller with SocketCAN.

## Important APIs/data structures
- `struct ems_pci_card` stores board version, channel count, PCI device, per-channel netdevs, configuration MMIO, and CAN controller MMIO.
- Version-specific read/write/post-IRQ callbacks handle PITA-2, PLX9030, and ASIX99100 register layouts.
- `ems_pci_check_chan()` probes SJA1000 presence by entering PeliCAN mode and reading back the CDR.
- `ems_pci_tbl` matches the supported EMS PCI and PCIe device IDs.

## Control flow
Probe enables the PCI device, allocates card state, selects version-specific BARs and channel limits, maps configuration and controller regions, validates the v1 EMS signature, releases ASIX reset if needed, resets the card, then iterates over possible channels. For each present channel it allocates an SJA1000 netdev, fills callbacks, clock, OCR/CDR, IRQ, and device ID, enables bridge interrupts, and calls `register_sja1000dev()`. Removal unregisters and frees registered channels, unmaps BARs, frees state, and disables the PCI device.

## Dependencies
The file depends on PCI, MMIO, SocketCAN, and the common SJA1000 APIs from `sja1000.h`.

## Integration points
The driver plugs into the PCI core via `module_pci_driver()`. SJA1000 integration is through `alloc_sja1000dev()`, callback assignment, `register_sja1000dev()`, `unregister_sja1000dev()`, and `free_sja1000dev()`.

## Risks
The source contains a stray closing brace after the PCI enable failure branch in the listed file, which would be a build blocker if not already handled by surrounding generated context. Version-specific BAR offsets and interrupt-ack sequences are hardware-sensitive. Failure cleanup calls the full delete path, so partially initialized `card` fields must remain safe. Channel detection depends on successful PeliCAN CDR readback.

## Test/build signals
Build should compile the EMS PCI object with `CONFIG_CAN_EMS_PCI`. Runtime signals include detection logs, channel registration logs, bridge interrupt acknowledgment, and successful cleanup after probe failure or device removal.
