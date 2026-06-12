# Research: sources/linux/drivers/s390/cio/vfio_ccw_fsm.c

## Purpose
`vfio_ccw_fsm.c` implements the vfio-ccw finite state machine. It validates user I/O requests, translates and starts channel programs, executes asynchronous halt/clear commands, processes interrupts, opens and closes subchannels, and transitions devices among standby, idle, processing, pending, and not-operational states.

## Important APIs/Data Structures
The externally visible object is `vfio_ccw_jumptable`. Important helpers are `fsm_io_request()`, `fsm_io_helper()`, `fsm_do_halt()`, `fsm_do_clear()`, `fsm_irq()`, `fsm_open()`, `fsm_close()`, `fsm_notoper()`, and `get_schid()`.

## Control Flow
In `IDLE`, an I/O request copies SCSW input, rejects transport mode, builds the channel program with `cp_init()` and `cp_prefetch()`, and starts it with `ssch()`. Successful start moves state to `CP_PENDING`; failures set `io_region->ret_code`, trace the error, free resources, and return to `IDLE`. Async requests dispatch HSCH or CSCH. Interrupts copy the per-CPU IRB and queue work. Open enables the subchannel and sets the ISC; close disables or quiesces the subchannel and frees any channel program.

## Dependencies
The file depends on s390 subchannel instructions `ssch`, `hsch`, and `csch`, CIO helpers, ISC constants, tracing/debug macros, and the channel-program APIs from the private header.

## Integration Points
`vfio_ccw_ops.c` raises I/O and async events from VFIO region writes. `vfio_ccw_drv.c` raises interrupt, close, and not-operational events. The jump table is wrapped by `vfio_ccw_fsm_event()` in `vfio_ccw_private.h`.

## Risks
State-specific return codes are part of userspace ABI behavior. Transport mode is explicitly unsupported. Close or not-operational events during pending I/O must clean up pinned pages and avoid leaving the subchannel enabled.

## Test/Build Signals
Test signals include correct `ret_code` for busy/retry/error states, successful SSCH start, HSCH/CSCH async handling, eventfd notification after `fsm_irq()`, and tracepoint output for FSM events and request failures.
