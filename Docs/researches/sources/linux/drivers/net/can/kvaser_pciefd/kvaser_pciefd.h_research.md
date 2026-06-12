# Research: sources/linux/drivers/net/can/kvaser_pciefd/kvaser_pciefd.h

## Purpose
`kvaser_pciefd.h` is the shared internal header for the Kvaser PCIe FD CAN driver. It defines common limits, hardware register offset/mask descriptor structures, driver-data hooks, firmware version storage, per-CAN-channel state, per-PCI-device state, and devlink port helper declarations.

## Important APIs/Data Structures
- Limits: `KVASER_PCIEFD_MAX_CAN_CHANNELS` caps channels at 8, `KVASER_PCIEFD_DMA_COUNT` defines two DMA buffers, `KVASER_PCIEFD_DMA_SIZE` sets each DMA buffer to 4 KiB, and `KVASER_PCIEFD_CAN_TX_MAX_COUNT` caps per-channel TX bookkeeping at 17.
- `struct kvaser_pciefd_address_offset` stores hardware-specific register offsets for SERDES, PCI interrupt enable/status, system ID, loopback, shared RX FIFO, shared status/readback, and channel bases.
- `struct kvaser_pciefd_irq_mask` stores RX, per-channel TX, and aggregate IRQ masks.
- `struct kvaser_pciefd_dev_ops` currently provides a hardware-specific callback for programming DMA map registers.
- `struct kvaser_pciefd_driver_data` groups offset tables, IRQ masks, and device ops for variant-specific PCI IDs.
- `struct kvaser_pciefd_fw_version` stores parsed firmware major/minor/build.
- `struct kvaser_pciefd_can` is per CAN channel: it embeds `can_priv`, owns a `devlink_port`, points back to the PCI device state, stores channel MMIO base, bus error counters, IO control value, command/TX/ACK sequencing, error-report count, completed TX counters, a spinlock for sensitive registers, a bus-error-counter poll timer, and completions for start/flush operations.
- `struct kvaser_pciefd` is per PCI function: it stores the `pci_dev`, global MMIO base, channel pointers, variant driver data, DMA buffers, channel count, clock frequencies/conversion factor, and firmware version.
- External declarations expose `kvaser_pciefd_devlink_ops`, `kvaser_pciefd_devlink_port_register()`, and `kvaser_pciefd_devlink_port_unregister()`.

## Control Flow
This header has no executable flow, but it defines the state graph for the composite driver. The core implementation is expected to allocate one `struct kvaser_pciefd` per PCI device, discover firmware/clock/channel information, allocate DMA buffers, initialize up to eight `struct kvaser_pciefd_can` children, and use `driver_data` offsets/masks to access variant-specific registers. The devlink implementation is expected to register/unregister one devlink port per `kvaser_pciefd_can`.

Per-channel flows implied by the fields include CAN mode start/flush completions, command sequencing through `cmd_seq`, TX ring accounting through `tx_idx`/`ack_idx`/`tx_max_count`, error counter polling via `bec_poll_timer`, and sensitive register updates protected by `lock`.

## Dependencies
- Includes Linux SocketCAN device APIs, completions, PCI APIs, spinlocks, timers, fixed-width types, and devlink.
- The Makefile indicates this header is shared by `kvaser_pciefd_core.c` and `kvaser_pciefd_devlink.c`.
- Depends on variant tables and implementations outside this header to populate offsets, masks, ops, channel objects, DMA memory, and devlink callbacks.

## Integration Points
- Kbuild composes core and devlink objects into one driver; this header is the contract between them.
- The `devlink_port` embedded in each channel ties network CAN channels to devlink management visibility.
- `struct can_priv` first in `struct kvaser_pciefd_can` integrates channels with SocketCAN netdev private data.
- PCI probing and DMA setup must populate the parent `struct kvaser_pciefd` before channel netdevs can safely reference clocks, firmware version, DMA buffers, and register offsets.

## Risks
- Channel and DMA limits are compile-time constants; implementation code must bounds-check discovered hardware channel counts against `KVASER_PCIEFD_MAX_CAN_CHANNELS`.
- `dma_data` is an untyped `void *` array; ownership, allocation size, and DMA address pairing must be managed consistently in implementation files.
- Per-channel TX sequence fields are small `u8` counters; wraparound behavior must match hardware protocol.
- The spinlock comment names sensitive registers such as MODE; missing lock use in implementation could race mode changes, interrupts, or timers.
- Devlink lifecycle must match netdev/channel lifecycle because `devlink_port` is embedded directly in channel state.

## Test/Build Signals
- Header compile coverage comes from the composite `kvaser_pciefd` build.
- Build must resolve `kvaser_pciefd_devlink_ops` and port register/unregister functions from the devlink component.
- Runtime signals, inferred from the declarations, include successful PCI probe, correct channel count limiting, devlink port registration per CAN channel, DMA map programming through variant ops, CAN channel start/flush completions, TX acknowledgement accounting, and periodic bus error counter polling.
