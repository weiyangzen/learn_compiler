# Research: sources/linux/drivers/s390/cio/device.h

## Purpose
Declares the ccw device state machine contract and internal helpers used by the s390 I/O subchannel and ccw device implementation.

## Important APIs/Data Structures
`enum dev_state` lists ccw device FSM states from recognition, offline, verify, online, boxed, disconnected, CMF update, and recovery states. `enum dev_event` lists FSM events. `dev_jumptable` maps states/events to handlers. Inline helpers `dev_fsm_event()` and `dev_fsm_final_state()` dispatch events and test final states. The header declares recognition, online/offline, sense, request, path grouping, timeout, recovery, and CMF helper functions.

## Control Flow
`dev_fsm_event()` increments interrupt statistics for interrupt events, then calls the current state's event handler from `dev_jumptable`. Other files call the declared helpers to start recognition, verify paths, disband PGIDs, process timeouts, schedule recovery, and update CMF state.

## Dependencies
Depends on s390 ccw device definitions, timers, wait queues, notifier support, kernel IRQ statistics, and local `io_sch.h`. It relies on `struct ccw_device_private` state fields defined by the broader CIO device implementation.

## Integration Points
`device.c` uses final-state checks and helper declarations throughout online/offline, event, and recovery paths. Other device FSM implementation files provide the actual handlers and helper bodies. `cmf.c` uses retry hooks declared here for deferred measurement operations.

## Risks
The jump table must cover every valid state/event pair. `dev_fsm_event()` trusts `cdev->private->state`, so corrupted or out-of-range state would call invalid memory. Interrupt accounting depends on preserving the CMF special states.

## Test/Build Signals
Compile with all ccw device FSM source files. Runtime signals include stable state transitions during recognition, online/offline, path verification, timeouts, CMF enablement, disconnect/recovery, and correct interrupt statistics.
