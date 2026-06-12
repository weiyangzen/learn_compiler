# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/eq.c

## Purpose

`eq.c` implements mlx4 event queues and interrupt delivery. It creates and destroys EQs, maps event types to EQs, handles legacy INTx and MSI-X interrupts, dispatches completion and asynchronous firmware events, forwards relevant events to SR-IOV slaves, and assigns completion vectors to ports.

## Important APIs/Data Structures

- `mlx4_init_eq_table()` and `mlx4_cleanup_eq_table()` allocate UAR mappings, EQ bitmaps, EQ objects, IRQ names, IRQ handlers, async event mapping, and cleanup in reverse order.
- `mlx4_create_eq()` and `mlx4_free_eq()` allocate coherent EQ pages, write MTTs, issue `SW2HW_EQ`/`HW2SW_EQ`, initialize tasklet state, and release resources.
- `mlx4_eq_int()` is the central event dispatcher for `struct mlx4_eqe`.
- `mlx4_MAP_EQ_wrapper()` and `mlx4_MAP_EQ()` map/unmap firmware event masks to EQ numbers.
- `mlx4_assign_eq()`, `mlx4_release_eq()`, `mlx4_is_eq_vector_valid()`, `mlx4_get_eqs_per_port()`, `mlx4_is_eq_shared()`, and `mlx4_eq_get_irq()` expose EQ vector allocation/query services.
- SR-IOV event helpers include `mlx4_slave_event()`, `mlx4_gen_slave_eqe()`, `mlx4_gen_pkey_eqe()`, `mlx4_gen_guid_change_eqe()`, `mlx4_gen_port_state_change_eqe()`, `set_and_calc_slave_port_state()`, and `mlx4_master_handle_slave_flr()`.

## Control Flow

Initialization allocates per-EQ state, initializes the EQ bitmap over firmware EQ numbers, maps the interrupt-clear register for non-slaves, allocates IRQ name storage, creates one async EQ and multiple completion EQs, requests either the async MSI-X IRQ or a shared legacy IRQ, maps asynchronous event types to the async EQ, and arms the async EQ consumer index.

Interrupt handlers call `mlx4_eq_int()`. The legacy handler clears the device interrupt and scans all EQs, while the MSI-X handler processes the single EQ passed as IRQ data. `mlx4_eq_int()` loops over software-owned EQEs, reads event contents after `dma_rmb()`, dispatches by event type, advances `cons_index`, periodically updates the hardware CI to avoid overflow, and finally arms the EQ.

Completion events call `mlx4_cq_completion()`. QP, SRQ, and CQ errors are either forwarded to owning slaves when this PF is master or delivered locally through `mlx4_qp_event()`, `mlx4_srq_event()`, and `mlx4_cq_event()`. Port-change events notify local notifier chains, update port sensing state, and may synthesize slave-visible link events based on port type, bonding, admin link state, and IB alias-GID state. Command events complete `mlx4_cmd_event()`. Operation-required, communication-channel, FLR, fatal-warning, port-management-change, and recoverable-error events enqueue work or log/dispatch as needed.

Vector assignment chooses a requested valid EQ when possible or the least-used active EQ for the port. On first use of an MSI-X vector, it requests the IRQ, applies affinity hints, arms the EQ, and increments the reference count.

## Dependencies

This file depends on Linux IRQ, DMA, CPU rmap, tasklet, workqueue, spinlock, mutex, and bitmap APIs. It depends on mlx4 firmware commands from `fw.h`, command completion machinery, CQ/QP/SRQ resource ownership lookup, SR-IOV master/slave state, port mapping helpers, notifier dispatch, and resource cleanup helpers.

## Integration Points

- Completion EQs are consumed by CQ processing code across Ethernet and RDMA users.
- Async events feed device notifier subscribers through `mlx4_dispatch_event()` in `intf.c`.
- SR-IOV master logic forwards events into slave event queues and firmware-generated EQEs.
- Port link state transitions coordinate with mlx4 Ethernet/IB upper-layer drivers through event notifiers and auxiliary device users.
- EQ vector assignment is used by CQ allocation paths that need a completion vector and IRQ number.

## Risks

- EQ owner-bit logic depends on queue wrap parity, EQE size/factor, and memory barriers; mistakes can drop or double-process events.
- Cleanup ordering is critical: IRQs are freed, tasklets disabled, HW2SW issued, MTTs released, pages freed, UARs unmapped, and bitmaps cleaned.
- SR-IOV event forwarding rewrites port fields for slave-visible topology; incorrect conversion can leak host topology or misroute link events.
- Port state transitions for IB use a small state machine and rely on alias-GID events; incorrect ordering can suppress required up/down notifications.
- Vector assignment must avoid the async EQ and protect shared state with `pool_lock`.
- Legacy interrupt mode scans all EQs and depends on correct clear-register mapping.

## Test/Build Signals

Build coverage should include MSI-X, legacy IRQ fallback, SR-IOV/multifunction, RFS CPU rmap if configured, and async event support. Runtime signals include successful EQ table initialization, `mlx4_test_async()` and `mlx4_test_interrupt()` passing through NOP events, link up/down notifications reaching Ethernet/IB clients, completion interrupts under traffic, no EQ overflow warnings, clean VF FLR recovery, and stable IRQ affinity/vector assignment under CQ creation/destruction.
