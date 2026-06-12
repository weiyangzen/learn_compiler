# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_intr.c

## Purpose
`s5p_mfc_intr.c` provides wait helpers for MFC firmware command completion. It centralizes waiting on device-level and context-level wait queues, timeout handling, signal interruption handling, and reset of interrupt bookkeeping fields.

## Important APIs/Data Structures
- `s5p_mfc_wait_for_done_dev()` waits on `dev->queue` until `dev->int_cond` is set and `dev->int_type` matches the expected command or an error return.
- `s5p_mfc_wait_for_done_ctx()` does the same for `ctx->queue`, optionally using interruptible or non-interruptible waits.
- `s5p_mfc_clean_dev_int_flags()` clears `dev->int_cond`, `dev->int_type`, and `dev->int_err`.
- `s5p_mfc_clean_ctx_int_flags()` clears the equivalent context fields.
- `MFC_INT_TIMEOUT` and `S5P_MFC_R2H_CMD_ERR_RET` are the key timeout/error constants consumed by the wait predicates.

## Control Flow
Both wait helpers call a wait-queue timeout primitive with a predicate that accepts the requested command or the generic firmware error return. A zero return reports timeout; `-ERESTARTSYS` reports signal interruption; a firmware error command also returns failure after the wait succeeds. Success is reported as `0`; all timeout, signal, and firmware-error cases return `1`.

## Dependencies
The file uses Linux wait queues, jiffies conversion, errno values, and MFC debug/error logging. It depends on `s5p_mfc_common.h` for the device/context structures and command constants, and on `s5p_mfc_intr.h` for declarations.

## Integration Points
Command paths in the control, encoder, decoder, PM, and hardware operation layers clean interrupt flags before issuing firmware commands and call these helpers when they need synchronous completion. Interrupt handlers outside this file are responsible for setting `int_cond`, `int_type`, and `int_err` and waking the matching queue.

## Risks
The helpers return `1` for all failures rather than negative errno values, so callers must not treat the return as a conventional Linux error code. Correctness depends on interrupt handlers updating the condition/type before wakeup and callers cleaning stale flags before issuing a new command. The interruptible context wait can abort on signals, while the non-interruptible path cannot.

## Test/Build Signals
Build verifies wait-queue API use and command constant visibility. Runtime signals include successful SYS_INIT/open/close/sequence/frame waits, timeout logging when firmware does not respond, and proper error propagation when firmware returns `S5P_MFC_R2H_CMD_ERR_RET`.
