# Research: sources/linux/drivers/infiniband/hw/hfi1/qp.h

## Purpose

This header declares HFI1 QP-private flags, send scheduling helpers, QP-to-transmit-resource mapping APIs, debug support, and rdmavt callback functions. It forms the local interface between HFI1 verbs, SDMA/PIO, TID RDMA, and QP lifecycle code.

## Important APIs/Data Structures

- `hfi1_qp_table_size` is the module-configurable rdmavt QP table size.
- `hfi1_post_parms` is the operation-parameter table exported to rdmavt.
- HFI1-specific `s_flags` include AHG validity/clear, PIO drain wait, TID-space wait, TID-response wait, and send-engine halt.
- `hfi1_send_ok()` decides whether a QP can make send progress based on busy flags, IO waits, queued txreqs, response pending, and rdmavt send waits.
- `clear_ahg()` resets AHG state and frees a hardware AHG slot through SDMA if allocated.
- Public functions include QP wakeup, SDMA/send-context selection, scheduling, migration, private allocation/free, reset/error notifications, MTU conversion, waiter flushing, queue stopping, quiescing, port QP erroring, and unbusy handling.

## Control Flow

- Send paths call `hfi1_send_ok()` before scheduling first-leg progress.
- Error/reset paths call `clear_ahg()`, `flush_qp_waiters()`, `stop_send_queue()`, `quiesce_qp()`, and `notify_error_qp()` through rdmavt callbacks.
- QP path setup and migration use `qp_to_sdma_engine()` and `qp_to_send_context()` to bind a QP to transmit resources for its SC.
- Debug code calls `qp_iter_print()` while iterating the rdmavt QP table.

## Dependencies

- Includes Linux hash support, rdmavt QP definitions, HFI1 verbs declarations, SDMA declarations, and verbs txreq helpers.
- Uses `struct hfi1_qp_priv`, `struct sdma_engine`, `struct send_context`, `struct rvt_qp`, and `struct rvt_dev_info` defined outside the header.
- Depends on rdmavt state flags such as `RVT_S_BUSY`, `RVT_S_ANY_WAIT_SEND`, and `RVT_S_RESP_PENDING`.

## Integration Points

- `qp.c` implements most declarations.
- `pio.c` calls `hfi1_qp_wakeup()` to release PIO waiters.
- Verbs send logic uses `hfi1_schedule_send()` and QP private flags to coordinate progress.
- SDMA AHG cleanup is exposed through `clear_ahg()` and relies on `priv->s_sde`.

## Risks

- HFI1-specific flags occupy high bits of `qp->s_flags`; new flags must remain above `HFI1_S_MIN_BIT_MASK` and avoid rdmavt conflicts.
- `hfi1_send_ok()` is inline and central to progress. Any condition change can affect all send scheduling.
- `clear_ahg()` assumes `priv->s_ahg` exists and that `qp->s_ahgidx >= 0` means the SDMA engine owns a slot.
- Header-level inline behavior means callers must hold required locks according to the implementation contracts in `qp.c`.

## Test/Build Signals

- Build signal: changes to rdmavt flags or `struct hfi1_qp_priv` fields will fail in this header or its includers.
- Runtime signal: QPs blocked on PIO, SDMA, or TID waits should transition back to schedulable when the matching wakeup clears the flag.
- Reset signal: AHG state should be cleared and hardware slots freed when QPs reset or error.
