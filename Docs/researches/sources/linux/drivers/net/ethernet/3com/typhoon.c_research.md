# Research: sources/linux/drivers/net/ethernet/3com/typhoon.c

## Purpose

This file implements the PCI net_device driver for 3Com Typhoon/3CR990 adapters with an onboard 3XP processor. It manages PCI resource setup, firmware validation/download, 3XP boot and sleep transitions, descriptor rings shared with firmware, NAPI receive processing, transmit offloads, ethtool link/WOL controls, suspend/resume, and device teardown.

## Important APIs/Data Structures

- `typhoon_pci_tbl` identifies supported 3CR990/3C990B PCI devices and maps them to `typhoon_card_info`.
- `struct typhoon_card_info` records product names and capability flags such as crypto, fiber, and wakeup-reset requirements.
- `struct typhoon_shared` is the coherent DMA block shared with the 3XP firmware. It contains the boot interface, index block, TX/RX rings, command/response rings, free-buffer ring, and zero word.
- `struct typhoon` is the driver-private state for netdev, PCI device, MMIO/PIO mapping, rings, NAPI, firmware command state, stats snapshots, offload settings, WOL configuration, and link settings.
- `typhoon_netdev_ops` wires open, close, start_xmit, set_rx_mode, tx_timeout, stats, and address validation into the networking stack.
- `typhoon_ethtool_ops` exposes driver/firmware info, WOL, link status/settings, and fixed ring sizing.

## Control Flow

- `typhoon_init()` registers `typhoon_driver`; PCI probe enters `typhoon_init_one()`.
- `typhoon_init_one()` allocates the netdev, enables PCI, validates I/O and MMIO BARs, chooses MMIO or PIO, allocates coherent shared memory, resets the 3XP, initializes ring/interface pointers, boots the sleep image, reads the MAC address and sleep-image version, puts the adapter into D3 sleep, registers NAPI and netdev ops, and calls `register_netdev()`.
- Opening the interface requests firmware `3com/typhoon.bin`, wakes the device, requests the IRQ, enables NAPI, and calls `typhoon_start_runtime()`.
- `typhoon_start_runtime()` initializes rings and RX buffers, downloads runtime firmware in sections, boots the 3XP runtime image, sends firmware commands for packet size, MAC address, IRQ coalescing, transceiver selection, VLAN EtherType, offload tasks, RX filter, TX enable, and RX enable, then unmasks interrupts and starts normal operation.
- TX starts in `typhoon_start_tx()`, which builds packet, optional TSO, and fragment descriptors in the low-priority TX ring, maps skb data/fragments for DMA, updates the ready register, and stops the queue if worst-case descriptor space is unavailable.
- Interrupts are acknowledged in `typhoon_interrupt()`, which masks further interrupts and schedules NAPI. `typhoon_poll()` processes command responses, TX completions, high/low RX rings, refills free RX buffers, completes NAPI, and unmasks interrupts.
- RX processing in `typhoon_rx()` consumes firmware RX descriptors, handles copybreak versus skb handoff, recycles or replaces buffers, applies checksum and VLAN metadata, and submits packets via `netif_receive_skb()`.
- Close/suspend paths stop queues and NAPI, halt runtime firmware, preserve stats, reset the 3XP, free RX rings, reboot the sleep image, configure wake events when needed, and put the device into PCI D3.

## Dependencies

- PCI resource, power-management, wake, MWI, and DMA APIs.
- Linux firmware loader for `3com/typhoon.bin`.
- Netdevice, NAPI, skb, ethtool, VLAN, checksum, CRC32, and DMA mapping APIs.
- Hardware protocol definitions from `typhoon.h`, including descriptor layouts, commands, status values, and register offsets.
- Kconfig selects `CRC32` and requires PCI; the Makefile builds this source when `CONFIG_TYPHOON` is enabled.

## Integration Points

- Exposes module `typhoon` through `module_init()`/`module_exit()` and `MODULE_FIRMWARE(FIRMWARE_NAME)`.
- Integrates with the firmware loader and expects a valid Typhoon firmware file with the `TYPHOON` header and well-formed sections.
- Integrates with the networking stack through NAPI, netdev ops, TX checksum, TSO, scatter-gather, VLAN TX/RX, RX checksum, stats, and carrier state.
- Integrates with ethtool for firmware version reporting, WOL selection, link mode selection, and ring parameter reporting.
- Integrates with system suspend/resume through `SIMPLE_DEV_PM_OPS`.

## Risks

- Runtime operation depends on firmware availability and correct firmware section formatting; missing firmware makes probe succeed but open fail.
- Command responses are polled with tight udelay loops and an `awaiting_resp` race workaround, so command sequencing and interrupt timing are delicate.
- The driver assumes 32-bit DMA addressing even though descriptors have high address fields; widening DMA masks would require more than a local change.
- TX descriptor cleanup stores skb pointers as firmware-opaque values and unmaps fragment descriptors separately; descriptor type corruption can leak or free the wrong object.
- RX buffers cannot use the normal 2-byte alignment workaround because of firmware DMA limitations, affecting packet alignment assumptions.
- WOL magic packet support is warned as incompatible with always-on VLAN offload in suspend.

## Test/Build Signals

- Build signal: `CONFIG_TYPHOON` should build `typhoon.o` and resolve firmware, PCI PM, NAPI, VLAN, ethtool, and CRC32 dependencies.
- Probe signal: successful logs should include MMIO/PIO mode, MAC address, product name, and sleep-image version.
- Open signal: `request_firmware("3com/typhoon.bin")`, runtime download, runtime boot, RX/TX enable commands, and carrier updates should succeed.
- Traffic signal: validate TX checksum, TSO, SG, VLAN tag insertion/stripping, RX checksum, RX copybreak, and queue stop/wake paths.
- Failure signal: firmware load errors, boot/status timeouts, "halt timed out waiting for Tx", and TX timeout recovery logs indicate the main recovery paths.
