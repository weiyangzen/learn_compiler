# Research: sources/linux/drivers/slimbus/sched.c

## Purpose
Provides the SLIMbus scheduler helper for entering and leaving clock pause. The file contains the exported `slim_ctrl_clk_pause()` API used by controller drivers and clients to coordinate low-power bus clock transitions.

## Important APIs/data structures
The central API is `slim_ctrl_clk_pause(struct slim_controller *ctrl, bool wakeup, u8 restart)`. It manipulates `struct slim_sched`, especially `clk_state`, `pause_comp`, and `m_reconf`, and uses `DEFINE_SLIM_BCAST_TXN` plus `slim_do_transfer()` to emit SLIMbus reconfiguration messages.

## Control flow
For wakeup, the function waits for any previous pause completion, calls the controller `wakeup` callback if the bus is paused, and marks the scheduler active. For pause entry, it rejects invalid restart values, checks all TID slots for pending transactions under `txn_lock`, marks `SLIM_CLK_ENTERING_PAUSE`, sends BEGIN_RECONFIGURATION, NEXT_PAUSE_CLOCK, and RECONFIGURE_NOW, then sets either `SLIM_CLK_PAUSED` and completes `pause_comp` or restores `SLIM_CLK_ACTIVE` on error.

## Dependencies
Depends on internal SLIMbus definitions in `slimbus.h`, the core transfer function `slim_do_transfer()`, Linux mutex/completion/spinlock primitives, and the controller's optional `wakeup` callback.

## Integration points
Controller drivers call this API to execute the spec-defined clock-pause sequence without duplicating transaction checks. It participates in the same TID IDR and reconfiguration mutex used by stream/channel setup.

## Risks
The pause path refuses to run while any TID is pending, so callers must handle `-EBUSY`. A controller with no `wakeup` callback can still transition scheduler state to active if already active but cannot physically wake paused hardware. Timeout while waiting for an earlier pause leaves the caller with `-ETIMEDOUT`.

## Test/build signals
Build signal is the exported GPL symbol resolving for SLIMbus users. Runtime tests should cover pause with pending transactions, pause/wakeup sequencing, invalid restart values, and a controller-specific wakeup implementation.
