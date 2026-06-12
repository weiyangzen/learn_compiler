# Research: sources/linux/drivers/infiniband/hw/hfi1/pio.c

## Purpose

This file implements HFI1 PIO send-context management. It sizes and allocates send contexts, controls global PIO send state, initializes credit-return memory, enables/disables/restarts contexts, allocates and releases PIO buffers through a shadow ring, manages PIO waiters, and builds the RCU mapping from virtual lanes to kernel send contexts.

## Important APIs/Data Structures

- `struct send_context` is the live PIO context: hardware identity, PIO base address, credit counters, shadow ring, locks, wait list, credit interrupt state, and halt work.
- `struct send_context_info` records configured type, base, credit size, allocation state, and live `send_context` pointer.
- `struct pio_buf` tracks one allocated PIO buffer and callback state until credits return.
- `init_sc_pools_and_sizes()` computes context counts and block sizes for `SC_KERNEL`, `SC_ACK`, `SC_USER`, and `SC_VL15`.
- `sc_alloc()`, `sc_enable()`, `sc_disable()`, `sc_free()`, and `sc_restart()` own context lifecycle.
- `sc_buffer_alloc()` and `sc_release_update()` are the allocation/release fast path.
- `pio_map_init()`, `pio_select_send_context_vl()`, and `pio_select_send_context_sc()` map traffic selectors and VL/SC values to kernel send contexts.

## Control Flow

- `init_sc_pools_and_sizes()` starts from total PIO blocks, applies fixed and pool-based allocations, resolves wildcard counts such as per-VL and per-CPU, caps context sizes, and stores final sizes in `dd->sc_sizes`.
- `init_send_contexts()` allocates credit-return DMA memory, `dd->hw_to_sw`, and `dd->send_contexts`, then assigns credit bases and sizes for every software send context slot.
- `sc_alloc()` reserves a software/hardware context pair, programs context CSRs, configures opcode/VL/PKey/integrity checks, points credit returns at coherent DMA memory, initializes credit threshold policy, and allocates a shadow ring for non-user contexts.
- `sc_enable()` serializes the hardware PIO init engine, clears errors and counters, resets software allocation state, initializes the context, enables its CSR bit, and flushes the write before allowing PIO writes.
- `sc_buffer_alloc()` checks enable state and available credits, refreshes free counters if needed, records a shadow-ring entry with `sent_at`, advances fill/head with ordering barriers, and returns a `pio_buf`.
- `sc_release_update()` reads the hardware credit-return counter, advances `free`, fires callbacks for shadow-ring entries whose `sent_at` has passed, and wakes PIO waiters through `sc_piobufavail()`.
- Freeze/link-down/error flows use `sc_stop()`, `pio_freeze()`, `pio_kernel_unfreeze()`, `pio_kernel_linkup()`, and `sc_restart()` to stop allocation, drain packets, disable contexts, and re-enable them when safe.
- `pio_map_init()` builds a new VL map, rounds non-power-of-two dimensions up for mask selection, updates thresholds per VL MTU, publishes the map under RCU, and frees old maps after a grace period.

## Dependencies

- HFI1 hardware CSR accessors, send-context register definitions, PIO constants, VL/SC mapping helpers, and capability flags from `hfi.h`.
- QP scheduling and wakeup helpers from `qp.h`.
- Tracepoints from `trace.h`.
- Linux locking, RCU, workqueue, waitqueue, DMA coherent allocation, NUMA, per-CPU, and delay APIs.

## Integration Points

- Verbs send code allocates `pio_buf` objects and copies packets into PIO memory using `pio_copy.c` routines.
- QP wait paths add entries to `send_context.piowait`; credit-return interrupts call `sc_group_release_update()` and eventually wake QPs.
- User contexts are allocated elsewhere but share `sc_alloc()`, `sc_enable()`, `sc_disable()`, and integrity programming.
- `qp_to_send_context()` uses `pio_select_send_context_sc()` to map QPs to send contexts.
- Debugfs uses `seqfile_dump_sci()` to inspect context state.

## Risks

- Shadow-ring ordering is critical: the releaser can observe a new head after `smp_wmb()`, so fields needed by release must be initialized first.
- Credit counters wrap and use hardware-provided low bits; changes must preserve wrap-safe arithmetic.
- `sc_disable()` drains packets and waiters while interrupts may still be in flight, so locking around `piowait` and release state must remain paired.
- `sc_buffer_alloc()` disables preemption and increments per-CPU allocation counters; callers must finish copies through `pio_copy()` or `seg_pio_copy_end()` to decrement and re-enable.
- RCU VL map replacement must not free old maps before readers exit.
- PIO init engine is device-global and serialized by `dd->sc_init_lock`; bypassing this risks hardware init races.

## Test/Build Signals

- Build signal: this file binds many generated CSR field macros; compile errors usually reflect register-definition drift.
- Init signal: successful driver startup should report unused send context blocks at most and create VL15 plus data VL contexts.
- Runtime signal: PIO sends should allocate buffers, receive credit returns, and keep `sr_head`, `sr_tail`, `fill`, and `free` moving without waiter starvation.
- Error signal: context halt should schedule `halt_work`, run `sc_restart()`, and re-enable the context or log a specific timeout.
- Debug signal: `seqfile_dump_sci()` output should show sane base/credit values, flags, shadow-ring positions, and credit counters.
