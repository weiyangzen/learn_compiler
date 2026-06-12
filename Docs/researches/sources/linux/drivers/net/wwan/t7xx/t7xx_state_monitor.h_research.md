# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_state_monitor.h

## Purpose
This header defines the t7xx modem FSM states, events, commands, exception reasons, IRQ types, public state values, command flags, FSM data structures, and exported monitor APIs.

## Important APIs/data structures
Enums define internal FSM states, queued event IDs, command IDs, exception reasons, modem IRQ classifications, and public `enum md_state`. `struct t7xx_fsm_ctl` owns command/event queues, waitqueues, locks, FSM thread, exception flag, notifier list, and last device status. `struct t7xx_fsm_event` carries variable-length event data. `struct t7xx_fsm_command` carries command flags, completion result, and kref. `struct t7xx_fsm_notifier` lets other subsystems subscribe to modem state transitions.

## Control flow
The header supports the command/event queue model implemented in `t7xx_state_monitor.c`: interrupts and control messages append work, the FSM thread consumes commands, and notifiers receive state transitions.

## Dependencies
It includes Linux bit, sched, spinlock, type, and waitqueue headers plus modem operation definitions.

## Integration points
Modem ops, port proxy, control message handling, netdev, and PCI reset paths all use these APIs to drive or observe modem state.

## Risks
Enum values are used across multiple files and sometimes stored in flags, so reordering can change behavior. `FSM_CMD_EX_REASON` reserves bits 23:16 in command flags; new flags must not overlap. Variable-length event data requires callers to pass correct lengths.

## Test/build signals
Build coverage validates declarations. Runtime signals include stable FSM command processing, correct notifier callbacks, safe event append/clear behavior, and expected state values in netdev/port decisions.
