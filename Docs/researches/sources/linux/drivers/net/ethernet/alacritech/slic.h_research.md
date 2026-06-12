# Research: sources/linux/drivers/net/ethernet/alacritech/slic.h

## Purpose
`slic.h` is the private hardware and driver-state header for the Alacritech SLICOSS PCI Ethernet driver. It defines register offsets, status bits, firmware names, EEPROM layouts, queue descriptors, statistics, and the root `struct slic_device`.

## Important APIs and Data Structures
Register definitions cover reset, interrupt control/status, host buffer rings, command buffers, write control store, response buffers, link/config UPRs, MAC/PHY programming, multicast masks, power/quiesce, 64-bit variants, receive sequencer firmware download, VLAN, and host ID.

Hardware identity constants include Alacritech vendor/device IDs for Mojave and Oasis devices plus subsystem IDs for copper/fiber variants. Firmware constants name main and receive-sequencer images for both models.

Core state includes `struct slic_device`, which owns the PCI device, netdev, MMIO base, shared memory, NAPI object, RX/TX/status queues, stats, UPR list, link lock, speed/duplex/promisc flags, fiber flag, and model identifier.

Queue and DMA structures include `struct slic_stat_queue`, `struct slic_tx_queue`, `struct slic_rx_queue`, and their descriptor/buffer types. EEPROM structures `struct slic_mojave_eeprom` and `struct slic_oasis_eeprom` provide model-specific parsing for MAC addresses and code size.

Inline APIs `slic_read()`, `slic_write()`, and `slic_flush_write()` wrap MMIO access and flush writes through `SLIC_REG_HOSTID`.

## Control Flow
The header has no standalone runtime flow. Its constants drive the driver lifecycle: probe identifies hardware, firmware loading writes WCS/RCV_WCS registers, open allocates queues and shared memory, interrupts read shared ISR data, NAPI drains RX/TX completions, and close tears everything down.

## Dependencies
The header depends on Linux netdevice, spinlock, DMA mapping, PCI, lists, types, and u64 stats sync APIs.

## Integration Points
`slicoss.c` consumes essentially all definitions in this header. Kconfig selects CRC32 for multicast hash support. Firmware names in the header are declared via `MODULE_FIRMWARE()` in the C file.

## Risks
Hardware descriptors and EEPROM structures are tightly packed hardware contracts; field changes can break DMA or MAC extraction. Several ring sizes require powers of two and are used with bitmask wrapping. Stats macros require correct `u64_stats_sync` usage. Firmware names and sizes are not validated by the header, so runtime firmware parsing must guard against malformed files.

## Test and Build Signals
Build signals include successful compilation of `slicoss.c` against these definitions. Runtime signals include PCI ID matching, firmware request success for model-specific files, valid EEPROM checksum and MAC address extraction, queue allocation with expected alignment, and interrupt/status decoding without warnings.
