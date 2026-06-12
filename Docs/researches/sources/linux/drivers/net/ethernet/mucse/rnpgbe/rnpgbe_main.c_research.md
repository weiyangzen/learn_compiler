# Research: sources/linux/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_main.c

## Purpose

`rnpgbe_main.c` is the PCI and netdev front end for the Mucse 1GbE adapter driver. It matches supported PCI IDs, enables PCI resources, maps BAR 2, initializes firmware mailbox state, registers a netdev, and handles remove/shutdown. The datapath is skeletal: open and close are no-ops, and transmit drops packets.

## Important APIs/data structures

- `rnpgbe_pci_tbl[]` maps Mucse N210/N210L/N500 IDs to board types.
- `rnpgbe_netdev_ops` provides `.ndo_open`, `.ndo_stop`, and `.ndo_start_xmit`.
- `rnpgbe_add_adapter()` allocates and initializes `struct mucse` private state and the netdev.
- `rnpgbe_probe()` enables PCI memory, DMA mask, regions, bus mastering, saves PCI state, and calls adapter setup.
- `rnpgbe_rm_adapter()`, `rnpgbe_remove()`, and shutdown helpers unwind netdev and PCI state.

## Control flow

- Probe enables the PCI device, sets a 56-bit coherent DMA mask, requests memory regions, enables bus mastering, saves PCI state, and calls `rnpgbe_add_adapter()`.
- Adapter setup allocates a multiqueue Ethernet netdev, maps BAR 2 with `devm_ioremap()`, initializes board-specific hardware/mailbox state, sends a firmware power-up notification, synchronizes with firmware, resets hardware, obtains a MAC address, and registers the netdev.
- Transmit obtains `struct mucse`, frees the SKB, increments `tx_dropped`, and returns `NETDEV_TX_OK`.
- Remove unregisters the netdev, sends powerdown notification, frees the netdev, releases PCI regions, and disables the device.
- Shutdown detaches the netdev, closes it if running, and disables the PCI device.

## Dependencies

- Depends on PCI, netdevice, rtnetlink, Ethernet address helpers, and local chip/mailbox headers.
- Calls chip-level helpers from `rnpgbe_chip.c` and firmware sync from `rnpgbe_mbx_fw.c`.
- Requires BAR 2 to contain the device MMIO window used by mailbox code.

## Integration points

- Registers the `rnpgbe` PCI driver via `module_pci_driver()`.
- Exposes a Linux netdev after firmware is synchronized and MAC address is set.
- Uses Kconfig/Makefile symbol `CONFIG_MGBE` to enter the build.

## Risks

- The driver currently registers a netdev whose Tx path drops all packets and whose open/close paths do not configure queues or interrupts.
- Error handling distinguishes invalid firmware MAC from other mailbox failures; only invalid MAC falls back to random address.
- `devm_ioremap()` is used alongside manual `free_netdev()`/PCI cleanup; lifetime is tied to the PCI device, not the netdev.
- Shutdown assumes `pci_get_drvdata()` returns a valid `struct mucse`.

## Test/build signals

- Build should resolve PCI IDs, module metadata, and all helper symbols from chip/mailbox files.
- Probe signals include successful PCI enable, BAR mapping, firmware power-up, firmware sync, hardware reset, MAC assignment, and `register_netdev()`.
- Runtime testing should expect packet drops until real Tx/Rx rings are implemented; `tx_dropped` should increase on attempted transmit.
