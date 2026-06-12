# Research: sources/linux/drivers/net/ethernet/myricom/myri10ge/myri10ge.c

## Purpose

`myri10ge.c` is the full PCI netdev driver for Myricom Myri-10G adapters. It handles firmware selection/loading/adoption, SRAM command protocol, DMA ring setup, Tx/Rx datapaths, NAPI and interrupt handling, RSS slices, ethtool controls, multicast/MAC/MTU changes, optional DCA, watchdog reset recovery, suspend/resume, and PCI driver registration.

## Important APIs/data structures

- `struct myri10ge_priv` is the adapter-wide state: SRAM mapping, firmware names/version, command DMA buffer, PCI state, queue slices, interrupt mode, features, stats, watchdog, and module parameter state.
- `struct myri10ge_slice_state` holds per-slice Tx/Rx rings, NAPI, IRQ claim pointer, firmware stats DMA block, and optional DCA fields.
- `struct myri10ge_tx_buf`, `struct myri10ge_rx_buf`, and `struct myri10ge_rx_done` model host shadow rings, firmware doorbells, DMA mappings, and completion slots.
- `myri10ge_send_cmd()` is the central firmware command transport through SRAM `MXGEFW_ETH_CMD`.
- `myri10ge_netdev_ops` and `myri10ge_ethtool_ops` expose netdev and ethtool integration.
- `myri10ge_pci_tbl[]` matches Myricom Z8E device IDs.

## Control flow

- Probe allocates a multiqueue netdev, enables PCI, sets read request/DMA capabilities, maps BAR0 write-combined SRAM, reads EEPROM strings for MAC/product/serial, selects and loads firmware, probes RSS slices, allocates slice DMA state, resets firmware, configures features and MTU bounds, checks IRQ allocation, saves PCI state, initializes watchdog work/timer, and registers the netdev.
- Firmware loading requests a firmware file, validates the MCP header/version, copies it into SRAM with CRC readback verification, performs bootstrap handoff, enables dummy RDMA, and queries capabilities. If allowed, it can adopt compatible running firmware.
- Open resets firmware, configures RSS and interrupt queues, requests IRQs, chooses small/big receive buffer sizes, gets firmware ring offsets, allocates/fills rings, programs stats DMA and MTU/buffer sizes/TSO mode, brings Ethernet up, starts the watchdog, and wakes Tx queues.
- Rx interrupt handling schedules NAPI, consumes firmware completion slots, builds GRO fragment SKBs from page-backed buffers, handles VLAN tag popping for GRO, updates stats, and refills rings.
- Tx maps SKB head/frags to firmware descriptors, splits descriptors on `tx_boundary`, handles checksum/TSO flags, submits descriptors with valid-bit ordering, rings per-slice doorbells, and reclaims completions in interrupt context.
- Close stops watchdog/NAPI/queues, asks firmware to bring Ethernet down, waits for down notification, frees IRQs and rings, and marks the adapter stopped.
- Watchdog paths detect stuck queues or PCI/master/parity reset symptoms, reload firmware if needed, and reopen the device under RTNL.

## Dependencies

- Depends on PCI, DMA mapping, netdevice, NAPI, ethtool, firmware loader, CRC32, timers/workqueues, VLAN/GRO/GSO/checksum helpers, and optional DCA.
- Uses firmware ABI definitions from `myri10ge_mcp.h` and MCP image header definitions from `myri10ge_mcp_gen_header.h`.
- Requires firmware files named by module parameters/defaults, such as aligned/unaligned and RSS variants.

## Integration points

- Registers a PCI driver named `myri10ge` and a netdev with multiqueue Tx/Rx support.
- Exposes extensive module parameters for firmware override, MSI/MSI-X, coalescing, flow control, MTU, NAPI weight, RSS slices, ECRC behavior, and watchdog behavior.
- Integrates with ethtool for link settings, coalescing, pause, ring params, stats, message level, and physical ID LED behavior.
- Optional DCA registers a notifier and updates per-slice DCA tags.
- PM hooks close/reopen the device and manage dummy RDMA across suspend/resume.

## Risks

- Firmware command protocol, SRAM PIO ordering, and descriptor valid-bit ordering are memory-barrier sensitive.
- The local source contains clear suspicious duplicates, including duplicate firmware variable definition and duplicated ethtool/resume statements, which may cause compile failures or indicate merge damage.
- Ring accounting and DMA unmapping are complex; failures can leak mappings, double-free SKBs, or deadlock queues.
- Firmware fallback/adoption depends on compatible running firmware and has known multicast-filter workaround logic.
- Watchdog reset recovery touches PCI config restore and firmware reload while coordinating with netdev state.
- RSS/MSI-X slice probing temporarily loads alternate firmware and must restore previous firmware state on failure.

## Test/build signals

- Build should cover `CONFIG_MYRI10GE` with and without `CONFIG_MYRI10GE_DCA`; the local duplicate variable should be caught by compiler diagnostics if present.
- Probe signals include firmware validation, SRAM size sanity, MAC parsing, firmware load/adoption, slice allocation, reset success, IRQ allocation, and netdev registration.
- Runtime validation should exercise open/close, ping/throughput, TSO/TSO6 fallback, checksum offload, VLAN GRO handling, RSS queues, MSI/MSI-X/INTx modes, ethtool stats/coalescing/pause, MTU changes, suspend/resume, and watchdog recovery.
