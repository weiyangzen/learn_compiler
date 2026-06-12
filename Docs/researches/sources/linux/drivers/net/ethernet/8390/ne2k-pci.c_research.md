# Research: sources/linux/drivers/net/ethernet/8390/ne2k-pci.c

## Purpose

`ne2k-pci.c` is the PCI driver for NE2000-compatible NS8390 clone cards. It matches a set of PCI vendor/device IDs, validates the 8390 register block, reads the station address PROM, handles clone-specific transfer widths and full-duplex controls, and delegates common Ethernet behavior to the 8390 core.

## Important APIs and Data Structures

- `pci_clone_list[]` names supported clone chipsets and supplies flags such as `ONLY_16BIT_IO`, `ONLY_32BIT_IO`, `REALTEK_FDX`, `HOLTEK_FDX`, `FORCE_FDX`, and `STOP_PG_0x60`.
- `ne2k_pci_tbl[]` is the PCI device ID table.
- `ne2k_netdev_ops` connects open/close to local code and TX, timeout, stats, multicast, MAC operations, and optional poll-controller behavior to the 8390 core.
- `ne2k_pci_ethtool_ops` exposes driver info and message level controls.
- `ne2k_pci_reset_8390()`, `ne2k_pci_get_8390_hdr()`, `ne2k_pci_block_input()`, and `ne2k_pci_block_output()` provide clone-aware reset and remote-DMA transfer callbacks.
- `ne2k_driver` is the PCI driver with PM operations.

## Control Flow

`ne2k_pci_init_one()` enables the PCI device, checks BAR0 is an I/O resource, reserves the NE I/O extent, verifies a plausible 8390 register set, allocates an 8390 netdev, resets the card, reads the SAPROM via the NE dataport, selects page limits and transfer flags, fills `ei_status` with callbacks and clone flags, initializes the 8390 stopped, installs the MAC address, registers the netdev, and stores it in PCI driver data.

Open requests a shared IRQ, applies forced full-duplex setup for supported Realtek or Holtek chips when configured, and opens the 8390 core. Close closes the core and frees the IRQ. Remove unregisters the netdev, releases the I/O region, frees the netdev, and disables the PCI device. Suspend detaches the netdev; resume reinitializes the 8390 and reattaches.

RX/TX callbacks program remote-DMA registers. Transfer width is selected by clone flags: 16-bit-only cards use word I/O, most cards use long I/O with tail handling, and 32-bit-only cards round counts to longword boundaries. Transmit waits for `ENISR_RDC` and resets/reinitializes on timeout.

## Dependencies

The file depends on PCI, netdevice, etherdevice, ethtool, interrupt, I/O port, uaccess, and 8390 APIs. It uses core 8390 functions with non-underscored names (`ei_open`, `NS8390_init`, etc.) provided by the selected 8390 build integration.

## Integration Points

- PCI matching is exposed via `MODULE_DEVICE_TABLE(pci, ne2k_pci_tbl)` and `module_pci_driver(ne2k_driver)`.
- The network stack uses `ne2k_netdev_ops`.
- ethtool can report driver/version/bus info and get/set message level.
- Full-duplex setup integrates with module parameters `options[]` and `full_duplex[]`.

## Risks

- Clone-specific transfer-width flags are essential; using long I/O on a 16-bit-only chip or vice versa can corrupt packet data.
- Full-duplex configuration is based on chipset-specific magic register sequences with limited support.
- PCI probe returns `-ENODEV` for several different failure modes, which can obscure exact diagnostics outside logged messages.
- The global found-count indexing for module full-duplex parameters is sensitive to probe order.
- The inspected source has a duplicated `netdev_err()` argument line in `ne2k_pci_block_input()` and repeated comments, which are build/maintenance risks if present in the active source.

## Test and Build Signals

Build coverage requires PCI and NE2K PCI driver configuration. Probe tests should cover each supported PCI ID, BAR validation, I/O region conflicts, reset-ack failure, SAPROM reads, STOP_PG_0x60 chips, and failed `register_netdev()`. Runtime tests should cover shared IRQ open/close, 16-bit and 32-bit transfer paths including odd tails, forced full duplex on Realtek/Holtek chips, Tx RDC timeout reset, PM suspend/resume, and ethtool message-level operations.
