# Research: sources/linux/drivers/infiniband/hw/hfi1/pio.h

## Purpose

This header defines the HFI1 PIO send-context API and the core data structures shared by PIO allocation, packet copy, QP scheduling, and debug code. It documents send-context types, release reason bits, PIO buffer state, send-context state, credit-return memory, and VL-to-context mapping structures.

## Important APIs/Data Structures

- Send-context types are `SC_KERNEL`, `SC_VL15`, `SC_ACK`, and `SC_USER`, with `SC_MAX` as the count and `INVALID_SCI` for invalid mappings.
- `pio_release_cb` and `PRC_*` bits describe why a PIO allocation was released or cleaned up.
- `union mix` is a byte/QWORD helper used by segmented PIO copy routines.
- `struct pio_buf` tracks a single allocated PIO buffer, its MMIO start/end addresses, callback, `sent_at` credit count, and carry bytes for segmented writes.
- `struct send_context` holds the live hardware/software context state, including locks, credit counters, shadow ring, waiters, and halt handling.
- `struct pio_vl_map` and `struct pio_map_elem` describe the RCU-protected VL-to-kernel-send-context map.
- Prototypes cover context sizing/init, allocation/free, enable/disable/restart, buffer allocation, release update, credit interrupts, PIO map selection, copy routines, and debug dumping.

## Control Flow

- Initialization code calls `init_credit_return()`, `init_sc_pools_and_sizes()`, `init_send_contexts()`, and `init_pervl_scs()` to make PIO contexts usable.
- Send paths choose a context with `pio_select_send_context_sc()` or `pio_select_send_context_vl()`, allocate a `pio_buf` with `sc_buffer_alloc()`, write packet bytes via copy functions, and rely on credit-return update to release the buffer.
- Interrupt or polling paths call `sc_release_update()` or `sc_group_release_update()` to advance free credits and wake waiters.
- Link/error control paths use `sc_stop()`, `sc_flush()`, `sc_disable()`, `sc_restart()`, and global PIO control helpers declared elsewhere through this header.

## Dependencies

- Depends on `struct hfi1_devdata`, `struct hfi1_pportdata`, `struct rvt_qp_iter`, and other HFI1/RDMA structures provided by includers.
- Uses Linux types and primitives such as `spinlock_t`, `seqlock_t`, `work_struct`, `wait_queue_head_t`, `dma_addr_t`, RCU heads, per-CPU pointers, and MMIO annotations.
- The hardware constants referenced by implementations come from HFI1 generated register headers and `hfi.h`.

## Integration Points

- `qp.c` uses send-context selection and wakeup integration.
- `verbs.c` uses `sc_buffer_alloc()` and PIO copy prototypes to transmit packets.
- User context/file operation code can call `set_pio_integrity()` and context lifecycle helpers.
- Debugfs uses `seqfile_dump_sci()` and the visible structures to report PIO state.

## Risks

- The layout of `struct send_context` is performance-sensitive; comments explicitly mark cacheline-sensitive allocator and releaser fields.
- `struct pio_buf` assumes copy completion will balance per-CPU allocation counters and preemption state.
- RCU map structures use flexible arrays and power-of-two masks; callers must respect `actual_vls`, `vls`, and map lifetime.
- Release codes are bit fields, so callbacks must not assume only one reason is present.

## Test/Build Signals

- Build signal: this header fans out broadly, so prototype or structure changes surface as compile errors in PIO, verbs, QP, debugfs, and user-context code.
- Runtime signal: context allocation, send selection, copy completion, and credit return should keep wait queues and shadow rings consistent.
- Debug signal: `seqfile_dump_sci()` consumers can validate that structure fields remain coherent after changes.
