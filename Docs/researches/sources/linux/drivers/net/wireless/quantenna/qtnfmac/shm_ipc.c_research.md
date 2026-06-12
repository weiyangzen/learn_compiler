# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/shm_ipc.c

## Purpose
`shm_ipc.c` implements the shared-memory IPC primitive used by qtnfmac bus code to exchange packets with firmware. It manages a fixed shared region, new-data and ACK flags, interrupt callbacks, deferred inbound processing, synchronous outbound ACK waiting, and basic packet counters.

## Important APIs/data structures
- `qtnf_shm_ipc_init()` initializes one inbound or outbound IPC endpoint over a `struct qtnf_shm_ipc_region`.
- `qtnf_shm_ipc_free()` completes waiters during teardown.
- `qtnf_shm_ipc_send()` writes a payload to shared memory, raises `QTNF_SHM_IPC_NEW_DATA`, signals the peer interrupt callback, and waits for `QTNF_SHM_IPC_ACK`.
- Static helpers: `qtnf_shm_ipc_has_new_data()`, `qtnf_shm_handle_new_data()`, `qtnf_shm_ipc_irq_work()`, `qtnf_shm_ipc_irq_inbound_handler()`, and `qtnf_shm_ipc_irq_outbound_handler()`.
- Counters in `struct qtnf_shm_ipc`: `tx_packet_count`, `rx_packet_count`, and `tx_timeout_count`.

## Control flow
Inbound IRQ handling reads the shared-region flags and queues work when `QTNF_SHM_IPC_NEW_DATA` is present. The work item repeatedly handles packets while the new-data flag remains set, validates `data_len`, invokes the receive callback with the I/O-memory data pointer, writes `QTNF_SHM_IPC_ACK`, flushes the MMIO write, and signals the peer interrupt. Outbound send writes the length and data, applies DMA and CPU write barriers, marks `waiting_for_ack`, writes `QTNF_SHM_IPC_NEW_DATA`, signals the peer, and waits up to `QTN_SHM_IPC_ACK_TIMEOUT` for the outbound IRQ handler to observe ACK and complete the transfer.

## Dependencies
The file includes `<linux/types.h>`, `<linux/io.h>`, and `shm_ipc.h`. It depends on workqueues, completions, MMIO accessors (`readl`, `readw`, `writel`, `writew`, `memcpy_toio`), memory barriers (`dma_wmb`, `wmb`), `READ_ONCE`/`WRITE_ONCE`, and the shared-region layout from `shm_ipc_defs.h`.

## Integration points
- Bus-specific PCIe code provides the shared-memory mapping and interrupt callbacks.
- Inbound packet callbacks bridge received shared-memory data into qtnfmac control/data transport handling.
- Outbound users call `qtnf_shm_ipc_send()` after serializing a packet into a linear buffer.
- `qtnf_shm_ipc_irq_handler()` in the header dispatches hardware IRQ notifications into the selected direction-specific handler.

## Risks
- The receive callback gets an `__iomem` pointer; consumers must use I/O-safe access or copy routines.
- `qtnf_shm_ipc_send()` serializes one payload and waits for ACK, so concurrent senders need external serialization.
- Timeout leaves the peer state ambiguous; the code clears `waiting_for_ack` locally but the shared flags may still change later.
- Correct ordering depends on the explicit barriers and readback flushes; weakening them risks firmware seeing stale data or stale flags.

## Test/build signals
- `BUILD_BUG_ON()` checks that `struct qtnf_shm_ipc_region` keeps the expected 32-byte header and 4096-byte total register size.
- Runtime signals include monotonic packet counters, no `wrong rx packet size` errors, no `TX ACK timeout` errors, and successful interrupt/ACK ping-pong during firmware startup.
- Stress tests should cover maximum-size payloads, zero/truncated inbound lengths, teardown with blocked senders, and repeated IRQ bursts.
