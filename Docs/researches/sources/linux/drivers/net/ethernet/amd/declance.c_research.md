# Research: sources/linux/drivers/net/ethernet/amd/declance.c

## Purpose

This file implements the DECstation LANCE Ethernet driver for onboard IOASIC/PMAX devices and PMAD-AA TURBOchannel modules. It handles platform and TURBOchannel probing, DECstation-specific LANCE memory layouts, special copy routines for packed/padded buffers, descriptor-ring setup, TX/RX handling, interrupts, IOASIC DMA error handling, multicast filtering, timeout recovery, and module registration.

## Important APIs/Data Structures

- Card type constants `ASIC_LANCE`, `PMAD_LANCE`, and `PMAX_LANCE` select register, buffer, DMA, and copy behavior.
- `struct lance_rx_desc`, `struct lance_tx_desc`, and `struct lance_init_block` define the LANCE descriptor/init-block format, with extra padding for DEC DMA behavior.
- Offset helper macros `lib_ptr()`, `rds_ptr()`, and `tds_ptr()` abstract the shifted CPU layout used by IOASIC and PMAX variants.
- `struct lance_private` stores device type, DMA IRQ, LANCE registers, lock, ring indexes, CSR3 value, multicast timer, device link, and CPU/LANCE views of RX/TX buffers.
- `cp_to_buf()` and `cp_from_buf()` implement card-type-specific packet copying for normal PMAD memory, PMAX halfword-only memory, and IOASIC 16-byte-data/16-byte-gap packing.
- `lance_netdev_ops` exports open, close, transmit, timeout, receive-mode, MAC validation, and MAC address callbacks.
- `dec_lance_tc_driver` integrates PMAD-AA devices with TURBOchannel.

## Control Flow

- Module initialization registers the TURBOchannel driver and probes platform/onboard LANCE devices with `dec_lance_platform_probe()`.
- `dec_lance_probe()` allocates a netdev, configures memory/register/IRQ/ESAR locations according to card type, sets CPU and LANCE buffer pointer arrays, configures IOASIC DMA for ASIC devices, validates the station-address ROM pattern and mirrors, reads the MAC address, sets netdev ops and timer state, registers the netdev, and links onboard devices into `root_lance_dev`.
- `lance_open()` stops the chip, clears mode/multicast filters, initializes rings, loads CSR1/CSR2/CSR3, starts the queue, requests the main IRQ and optional DMA-error IRQ, enables IOASIC LANCE DMA when present, and starts the LANCE through `init_restart_lance()`.
- `lance_start_xmit()` pads short frames, writes TX descriptor length/misc, copies skb data with `cp_to_buf()`, gives ownership to hardware, advances `tx_new`, stops the queue if full, kicks TDMD, unlocks, and frees the skb.
- `lance_interrupt()` acknowledges CSR0 interrupt sources, handles RX and TX completion, records babble/missed/memory errors, restarts on memory errors, and re-enables interrupts.
- `lance_rx()` consumes completed RX descriptors, validates packet boundaries and errors, copies packet data through `cp_from_buf()`, submits skbs with `netif_rx()`, updates stats, and returns descriptors to hardware.
- `lance_set_multicast()` defers via timer if TX is active, otherwise stops the chip, rebuilds rings, sets promiscuous or hash filter state, reloads CSRs, restarts, and wakes the queue.

## Dependencies

- Linux netdevice, etherdevice, skbuff, timer, CRC, spinlock, TURBOchannel, and module APIs.
- DEC MIPS platform headers for IOASIC registers, interrupt numbers, address spaces, KN01 addresses, machine type, and system helpers.
- Optional `CONFIG_TC` support for PMAD-AA TURBOchannel modules.

## Integration Points

- Onboard platform devices are managed through internal root-device probing/removal rather than a formal platform driver.
- PMAD-AA modules integrate through the TURBOchannel bus when `CONFIG_TC` is enabled.
- IOASIC variants integrate with the IOASIC SSR and LANCE DMA pointer registers, including a separate DMA memory-error interrupt.
- The network stack integrates through `net_device_ops` and standard netdev registration.

## Risks

- This snapshot contains duplicated operations, including duplicate `dev->stats.rx_bytes += len`, duplicate `lance_load_multicast(dev)`, and duplicate final interrupt-enable write; these may be harmless in some cases but indicate source integrity issues.
- Hardware memory layouts differ sharply by card type; incorrect `shift_off()`/copy behavior can corrupt descriptors or packet data.
- IOASIC DMA enable/disable depends on global `ioasic_ssr_lock` and memory barriers; ordering mistakes can cause DMA faults.
- Multicast changes stop/restart the chip and use a retry timer when TX is active, creating timing-sensitive interactions with the data path.
- Station-address ROM validation is strict; probe fails if mirrored PROM bytes do not match expected patterns.

## Test/Build Signals

- Build signal: DECstation MIPS and optional TURBOchannel builds validate conditional paths and platform symbols.
- Probe signal: logs include driver version, device description (`IOASIC onboard LANCE`, `PMAD-AA`, or `PMAX onboard LANCE`), MAC address, IRQ, and registered netdev name.
- Runtime signal: packet stats, DMA error logs, memory-error restarts, multicast timer behavior, and TX timeout reset provide operational signals.
- Removal signal: platform exit should unregister all `root_lance_dev` devices, while TURBOchannel removal should release the MMIO region and netdev.
