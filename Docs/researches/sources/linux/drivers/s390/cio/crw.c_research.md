# Research: sources/linux/drivers/s390/cio/crw.c

## Purpose
Implements Channel Report Word collection and dispatch for s390 machine-check driven I/O events. It centralizes registration of handlers by reporting-source code and runs a kernel thread that drains CRWs.

## Important APIs/Data Structures
`crw_handlers[NR_RSCS]` stores registered handlers under `crw_handler_mutex`. `crw_nr_req` and `crw_handler_wait_q` coordinate requests to the collector thread. Public APIs are `crw_register_handler()`, `crw_unregister_handler()`, `crw_handle_channel_report()`, and `crw_wait_for_channel_report()`.

## Control Flow
`crw_machine_check_init()` starts the `kmcheck` thread and enables the channel report submask in control register 14. Machine-check notification calls `crw_handle_channel_report()`, incrementing the request count and waking the thread. `crw_collect_info()` repeatedly calls `stcrw()`, handles overflow by notifying all registered handlers, handles up to two chained CRWs, and dispatches the matching handler for each reporting-source code.

## Dependencies
Depends on s390 control-register manipulation, STCRW access from `ioasm.h`, kthreads, wait queues, mutexes, and CRW reporting-source constants. When CRW injection is enabled, the low-level STCRW path may supply artificial CRWs.

## Integration Points
`css.c`, `chsc.c`, and `chp.c` register handlers for subchannel, CSS, and channel-path report sources. `/proc/cio_settle` calls `crw_wait_for_channel_report()` before waiting for CSS work completion.

## Risks
The implementation only supports up to two chained CRWs and logs a warning for longer chains. Handler callbacks run while `crw_handler_mutex` is held, so handlers must not attempt recursive registration. Overflow handling broadcasts to all handlers and requires each subsystem to schedule broad re-evaluation.

## Test/Build Signals
Build with s390 CRW and machine-check support. Runtime signals include `kmcheck` thread creation, CRW handler registration success, correct dispatch for injected or hardware CRWs, overflow-triggered broad CSS evaluation, and `/proc/cio_settle` draining pending reports.
