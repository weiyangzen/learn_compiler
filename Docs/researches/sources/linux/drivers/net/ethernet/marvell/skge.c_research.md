# Research: sources/linux/drivers/net/ethernet/marvell/skge.c

## Purpose
`skge.c` is a PCI Ethernet driver for SysKonnect/Marvell Yukon and Genesis Gigabit Ethernet adapters. It implements PCI probe/remove, chip reset, per-port netdev setup, descriptor rings, NAPI RX/TX, PHY/MAC initialization for Genesis/XMAC and Yukon/GMAC families, ethtool support, WOL, multicast filtering, interrupt handling, error handling, suspend/resume, and optional debugfs diagnostics.

## Important APIs and Data Structures
- PCI identity and driver registration use `skge_id_table`, `skge_driver`, `skge_probe()`, `skge_remove()`, `skge_shutdown()`, module init, and module exit.
- Netdev operations are collected in `skge_netdev_ops`: open/stop, start_xmit, ioctl, get_stats, TX timeout, MTU change, address validation, multicast setting, MAC address setting, and optional netpoll.
- Ettool operations expose registers, WOL, message level, nway reset, EEPROM/VPD, ring parameters, pause settings, interrupt coalescing, LED identify, string/stat sets, hardware stats, and link settings.
- `struct skge_hw`, `struct skge_port`, `struct skge_ring`, `struct skge_element`, and descriptor types are defined in `skge.h` and manipulated here.
- Static queue/interrupt arrays (`txqaddr`, `rxqaddr`, `rxirqmask`, `txirqmask`, `napimask`, `portmask`) map logical ports to hardware queues and interrupt bits.
- Hardware-family helpers split into Genesis/XMAC paths (`genesis_*`, `xm_*`, Broadcom PHY helpers) and Yukon/GMAC paths (`yukon_*`, `gm_*`).

## Control Flow
Module init optionally forces 32-bit DMA on DMI-matched boards, initializes debugfs support, and registers the PCI driver. Probe enables the PCI device, requests BARs, sets DMA masks, maps registers, allocates `skge_hw`, resets and identifies the chip, creates one or two netdevs, registers them, and requests the shared IRQ immediately for dual-port boards.

Opening a port validates the MAC, allocates coherent descriptor memory for RX and TX rings, builds software ring elements, fills RX buffers, requests the IRQ for single-port boards, initializes the selected MAC/PHY family, partitions on-chip RAM buffers, configures BMU queues, starts the RX queue, enables LEDs and interrupts, enables NAPI, and programs multicast filters.

Transmit maps the SKB head and fragments into descriptors, chooses checksum offload control when requested, handles fragment unwind on mapping failure, marks descriptors owned by hardware, starts the TX queue, updates BQL accounting, and stops the netdev queue when ring space is low. TX completion in NAPI unmaps completed descriptors, consumes SKBs at EOF, updates BQL, and wakes the queue when space returns.

Receive polling clears queue interrupts, walks RX descriptors until budget or hardware ownership, validates descriptor/control/status/length, either copies small packets or swaps large SKBs, applies checksum-complete metadata, submits packets with GRO, reuses invalid descriptors, restarts the receiver, and unmasks NAPI interrupts on completion.

Interrupt handling masks via `B0_SP_ISRC`, schedules the PHY tasklet for external PHY events, schedules per-port NAPI for RX/TX queue interrupts, clears packet-arbiter timeouts, dispatches MAC interrupts, handles hardware errors, and rewrites the interrupt mask. PHY tasklet work handles Yukon or Broadcom PHY status changes outside hard IRQ context.

Closing a port disables TX and NAPI, masks interrupts, frees IRQ when appropriate, stops the MAC/PHY, stops TX/RX queues and RAM buffers, turns LEDs off, cleans TX/RX rings, frees software rings and coherent memory, and clears `skge->mem`.

## Dependencies
- Hardware register definitions, structures, and accessors from `skge.h`.
- Linux PCI, DMA mapping, netdevice, NAPI, ethtool, MII ioctl, debugfs, tasklet, timer, DMI, PM, and module APIs.
- Optional configs: `CONFIG_SKGE_GENESIS`, `CONFIG_SKGE_DEBUG`, `CONFIG_NET_POLL_CONTROLLER`, and `CONFIG_PM_SLEEP`.
- PCI VPD capability is used for EEPROM ethtool access.

## Integration Points
- Exposes one Linux netdev per hardware port and shares one `skge_hw` object across dual-port adapters.
- Ettool controls link mode, ring sizes, pause, coalescing, WOL, VPD, LED identify, and stats.
- Network stack integration includes checksum offload, SG, high DMA, RX checksum, NAPI GRO, BQL, multicast filters, and carrier/queue state.
- PM shutdown/suspend paths use WOL setup and PCI D3 state where enabled.
- Optional debugfs creates per-netdev ring dumps on netdev up events.

## Risks
- The driver has many hardware-specific workarounds and family branches; changes must preserve Genesis/XMAC, Broadcom PHY, Yukon copper/fiber, and Yukon-Lite quirks separately.
- Ring and DMA correctness depends on descriptor ownership bits, memory barriers, and the coherent descriptor region not crossing a 4G boundary.
- `skge_xmit_frame()` inspects `ipip_hdr(skb)->protocol` under `CHECKSUM_PARTIAL`; malformed or unexpected SKB layout assumptions could be hazardous.
- `skge_set_coalesce()` uses `ecmd->rx_coalesce_usecs` when choosing a TX delay in the TX branch, which looks suspicious if only TX coalescing is configured.
- Error handling for hardware PCI/parity faults may disable hardware-error interrupts if bits cannot be cleared, reducing later observability.
- Global static `skge_board_name()` buffer is not reentrant, though probe usage is limited.

## Test and Build Signals
- Build should cover configurations with and without Genesis, debugfs, netpoll, and PM sleep.
- PCI probe tests should verify DMA mask selection, DMI 32-bit-DMA fallback, single-port and dual-port registration, bad ROM MAC warnings, and unwind paths.
- Runtime tests should cover open/close, sustained RX/TX with SG and checksum offload, jumbo MTU, multicast/promiscuous modes, ethtool link/ring/pause/coalesce changes, TX timeout recovery, and hardware stat reads.
- Suspend/resume and shutdown tests should verify WOL programming and successful reinitialization after `skge_reset()`.
