# Research: sources/linux/drivers/net/fddi/defza.c

## Purpose

`defza.c` is the Linux network driver for DEC FDDIcontroller 700 and 700-C TURBOchannel devices. It maps the adapter memory window, enters driver mode, resets and initializes the board, discovers ring addresses through the INIT command, exposes Linux FDDI netdevice operations, and manages command, unsolicited, receive, transmit, SMT transmit, and SMT receive rings.

Unlike `defxx.c`, this driver targets the DEFZA hardware interface only. It is a TC-only driver with a single TC ID table entry for `PMAF-AA`.

## Important APIs and Data Structures

- Netdevice operations are defined inside `fza_probe()` and point to `fza_open`, `fza_close`, `fza_start_xmit`, `fza_set_rx_mode`, `fza_set_mac_address`, and `fza_get_stats`.
- Driver-private state is `struct fza_private` from `defza.h`. It stores MMIO pointers, RX skb and DMA arrays, ring pointers and indices, wait queues, spinlock, reset timer, queue state, stats, interrupt counters, and FDDI timing/configuration parameters.
- Hardware command path uses `struct fza_ring_cmd`, `union fza_cmd_buf`, and the command constants `FZA_RING_CMD_INIT`, `FZA_RING_CMD_MODCAM`, `FZA_RING_CMD_PARAM`, and `FZA_RING_CMD_MODPROM`.
- RX/TX data paths use `struct fza_ring_hst_rx`, `struct fza_ring_rmc_tx`, `struct fza_ring_smt`, and `struct fza_buffer_tx`.
- Register access is through `struct fza_regs` and the local `read*_o`, `write*_o`, `read*_u`, and `write*_u` shorthands. The file also provides block helpers `fza_reads()`, `fza_writes()`, `fza_moves()`, and `fza_zeros()` for MMIO command/data buffers.
- Reset and synchronization use wait queues `state_chg_wait` and `cmd_done_wait`, flags set from the interrupt handler, and `reset_timer` for recovery from a halted or stuck reset state.

## Control Flow

Module initialization registers `fza_driver` with the TURBOchannel bus. Probe allocates an FDDI netdevice, reserves and maps the TC memory resource, validates the `loopback` module parameter, initializes register and base ring pointers, wait queues, spinlock, interrupt mask, and reset timer, shuts down any prior console/firmware state, requests a shared IRQ, enables driver mode, resets the board, sends INIT, reads hardware address and firmware/ring parameters, closes the device back to the uninitialized state, assigns netdevice operations, and registers the interface.

Opening allocates and DMA maps `FZA_RING_RX_SIZE` 512-byte-aligned receive skb buffers. It sends INIT again, programs CAM and promiscuous settings through `fza_set_rx_mode()`, sends PARAM with timing and station values learned during probe, and waits for command completion. Closing stops the queue, deletes the reset timer, requests SHUT through Control A, waits for the uninitialized state, and unmaps/frees all RX buffers.

Command submission is centralized in `fza_cmd_send()`. It temporarily masks state-change interrupts, checks that the next command descriptor is host-owned, fills the command buffer according to command type, writes FZA ownership plus the command, polls the command ring through Control A, advances the command index, and restores the interrupt mask. `fza_init_send()` wraps INIT and waits for `FZA_EVENT_CMD_DONE`.

Transmit flow starts in `fza_start_xmit()`, which prepends a three-byte packet request header based on the FDDI frame control byte, temporarily masks SMT transmit-poll interrupts, and calls `fza_do_xmit()`. `fza_do_xmit()` checks available RMC transmit-ring capacity, copies frame data to adapter packet memory in 512-byte fragments, sets SOP/EOP/VBC flags, releases the first descriptor last, and triggers transmit polling. `fza_tx()` processes TX-done interrupts, updates statistics based on RMC completion codes, advances the completion index, and wakes the queue when there is enough ring space.

Receive flow is initialized by `fza_rx_init()`, which fills host receive descriptors from the mapped RX DMA array. `fza_rx()` processes host-owned RX descriptors, reads the RMC status and FDDI frame control byte, validates errors and frame length through `fza_rx_err()`, allocates a replacement RX skb, optionally forwards management frames to the SMT receive ring through `fza_do_recv_smt()`, adjusts the skb to skip preamble/start delimiter and omit FCS, passes it to `netif_rx()`, updates stats, and reposts the descriptor to the adapter.

Interrupt handling in `fza_interrupt()` reads and clears event bits, then handles command completion, TX done, RX poll, SMT TX poll, TX flush, link status change, unsolicited events, and state changes in a fixed order. State changes drive multi-step transitions from reset to uninitialized, initialized, running/maintenance, or halted. Halted state stops the queue, dumps registers, resets the board, and arms a timer-based fallback reset sequence.

## Dependencies

- Linux networking and FDDI APIs: `alloc_fddidev`, `register_netdev`, `fddi_type_trans`, `netif_rx`, queue and carrier helpers, multicast list helpers, and `struct net_device_stats`.
- Linux DMA and skb APIs: `dma_map_single`, `dma_unmap_single`, `dma_sync_single_for_cpu`, `dma_mapping_error`, and `__netdev_alloc_skb`.
- Linux TC bus APIs: `struct tc_driver`, `struct tc_device_id`, `to_tc_dev()`, TC resources, and TC interrupts.
- Kernel synchronization and timing: spinlocks, wait queues, `wait_event_timeout`, timers, `jiffies`, and `HZ`.
- Hardware layout and constants from `defza.h`.

## Integration Points

- `defza.h` supplies all register, ring, command, PRH, and private-state definitions consumed by this file.
- The module parameter `loopback` is used to select PARAM command loopback mode, with invalid values sanitized to normal mode during probe.
- Packet receive and transmit integrate with the Linux FDDI stack by preserving/constructing FDDI PRH and frame-control expectations and by calling `fddi_type_trans()`.
- The TC driver table advertises `PMAF-AA`; probe and remove are attached through `fza_driver`.
- The driver forwards suitable management frames between the host receive path and SMT rings, and mirrors SMT transmit frames into the RMC transmit ring.

## Risks

- Probe performs a full reset and INIT while the interface is not yet registered, then calls `fza_close()` to shut it down. Failures in this sequence must unwind IRQ, timer, MMIO, and resource state correctly.
- `fza_open()` may return after partial RX allocation, INIT, or PARAM failures. RX buffers allocated before a later failure need careful cleanup by callers or subsequent close/remove paths.
- Many MMIO buffer moves require word or doubleword access and round lengths to a multiple of four. Incorrect length calculations could copy stale bytes or violate hardware access restrictions.
- State transitions are interrupt-driven and coupled to wait queues. Lost or masked state-change or command-done interrupts cause timeout paths.
- Reset recovery for halted state relies on a timer toggling reset if the normal 45-second window expires.
- `fza_set_mac_address()` returns `-EOPNOTSUPP`, so user-requested MAC address changes are intentionally unsupported.

## Test and Build Signals

- Build coverage should include `CONFIG_TC` and FDDI networking support, because the driver depends on TURBOchannel types and `alloc_fddidev()`.
- Probe-time signals include version logging, successful MMIO reservation and mapping, successful IRQ request, reset completion, INIT completion, model/PMD identification, firmware revision output, successful close after initial discovery, and successful `register_netdev()`.
- Open/close signals include successful RX buffer allocation and DMA mapping, INIT and PARAM command completion, queue wake on running/maintenance state, SHUT completion, and full RX buffer unmap/free on close.
- Runtime signals include link carrier updates, TX/RX statistics changes, unsolicited RX-overrun accounting, SMT TX/RX ring movement, and successful recovery logs after a halted state.
