# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/shm_ipc.h

## Purpose
`shm_ipc.h` declares the qtnfmac shared-memory IPC endpoint, callback contracts, direction enum, timeout constant, public lifecycle/send functions, and inline IRQ dispatcher.

## Important APIs/data structures
- `QTN_SHM_IPC_ACK_TIMEOUT` defines the outbound ACK wait as two jiffies seconds.
- `struct qtnf_shm_ipc_int` wraps a peer-interrupt callback and opaque argument.
- `struct qtnf_shm_ipc_rx_callback` wraps an inbound packet callback and opaque argument.
- `enum qtnf_shm_ipc_direction` selects outbound or inbound endpoint behavior.
- `struct qtnf_shm_ipc` stores the shared region, direction, counters, ACK state, callbacks, IRQ handler function pointer, workqueue item, and TX completion.
- Public functions: `qtnf_shm_ipc_init()`, `qtnf_shm_ipc_free()`, `qtnf_shm_ipc_send()`, and inline `qtnf_shm_ipc_irq_handler()`.

## Control flow
Callers initialize an endpoint with direction-specific callbacks and a shared-memory region. Later hardware IRQ code calls `qtnf_shm_ipc_irq_handler()`, which dispatches through the function pointer selected by init. Outbound callers use `qtnf_shm_ipc_send()` and inbound handlers deliver data asynchronously through the configured work item and receive callback.

## Dependencies
The header includes kernel workqueue, completion, mutex, and spinlock headers plus `shm_ipc_defs.h`. It depends on the implementation in `shm_ipc.c` and on bus code supplying valid shared-memory mappings, workqueues, and interrupt callbacks.

## Integration points
- PCIe bus implementations embed or allocate `struct qtnf_shm_ipc` for firmware communication channels.
- Interrupt handlers call the inline dispatcher instead of inspecting flags directly.
- Higher-level packet paths receive payloads via `qtnf_shm_ipc_rx_callback`.

## Risks
- `qtnf_shm_ipc_irq_handler()` assumes `ipc` and `ipc->irq_handler` are initialized.
- `waiting_for_ack` is a byte coordinated with `READ_ONCE`/`WRITE_ONCE` in the implementation, but concurrent sends still require a single-owner discipline.
- Callback lifetimes must exceed outstanding work and send waits.

## Test/build signals
- Build checks the public function declarations against `shm_ipc.c`.
- Runtime validation should ensure IRQ dispatch works for both `QTNF_SHM_IPC_OUTBOUND` and `QTNF_SHM_IPC_INBOUND`.
- Useful debug signals are packet counters, timeout counts, and absence of use-after-free reports when freeing during active IPC.
