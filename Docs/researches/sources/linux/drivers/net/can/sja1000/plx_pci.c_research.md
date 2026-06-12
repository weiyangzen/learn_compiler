# Research: sources/linux/drivers/net/can/sja1000/plx_pci.c

## Purpose
This file implements a generic SJA1000 driver for many PLX90xx/PEX PCI bridge CAN cards. It maps card-specific bridge and channel BARs, performs required resets, detects SJA1000 chips, and registers each detected channel with SocketCAN.

## Important APIs/data structures
- `struct plx_pci_card_info` describes each supported board: name, channel count, CAN clock, OCR/CDR values, configuration BAR, per-channel BAR maps, and reset function.
- `struct plx_pci_card` stores detected netdevs, mapped bridge config address, and reset callback.
- `plx_pci_check_sja1000()` validates BasicCAN reset state and PeliCAN reset state.
- Reset helpers cover common PLX9030/9050/9052, PLX9056, Marathon PCI/PCIe, and ASEM dual-CAN raw boards.
- `plx_pci_tbl` maps many vendor/subsystem IDs to board info entries.

## Control flow
Probe retrieves board info from `driver_data`, enables the PCI device, allocates card state, maps bridge configuration space, resets the board using the selected reset function, then iterates through the configured channel maps. Each channel maps its BAR, sets SJA1000 callbacks and IRQ, probes for a valid chip, and registers the netdev with the board-specific clock/OCR/CDR. After at least one channel is registered, the driver enables bridge interrupts using PLX or PLX9056 register conventions. Removal unregisters channels, unmaps channel and config BARs, resets the card, disables bridge interrupts, frees state, and disables PCI.

## Dependencies
The file depends on PCI, MMIO, delays, SocketCAN, and the common SJA1000 core.

## Integration points
Board support is data-driven through `plx_pci_card_info`. SJA1000 integration uses common netdev allocation/registration and simple byte register callbacks. Bridge interrupt enable/disable is card family-specific but shared by all registered channels.

## Risks
The listed source contains duplicated initializer text in the MOXA card info and a duplicated ASEM reset-mask OR line; the former looks like a likely compile-time syntax issue in this snapshot, while the latter is redundant but harmless. BAR mappings differ by board and some use size zero for full BAR mapping, so card-info mistakes can map the wrong region. Reset functions perform hardware-specific side effects and delays. Failure cleanup calls the removal path on partially initialized cards, so null checks are critical.

## Test/build signals
Build uses `CONFIG_CAN_PLX_PCI`. Runtime signals include board detection by name, successful SJA1000 reset-state checks, channel registration logs, bridge interrupt delivery, and clean removal across all supported card-info variants.
