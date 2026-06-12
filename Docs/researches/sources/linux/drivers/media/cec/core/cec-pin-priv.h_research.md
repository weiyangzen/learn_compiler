# Research: sources/linux/drivers/media/cec/core/cec-pin-priv.h

## Purpose
This private header defines the internal state, callbacks, constants, and optional error-injection storage for the software CEC pin engine.

## Important APIs/Data Structures
`enum cec_pin_state` enumerates off, idle, transmit, receive, monitor IRQ, custom pulse, and low-drive states. `struct cec_pin` stores the adapter link, pin ops, worker thread, hrtimer, timing state, logical address mask, transmit and receive messages, pin-event ring buffer, timer overrun counters, error-injection flags, and optional `error_inj` arrays. Macros `call_pin_op` and `call_void_pin_op` guard pin callbacks against unregistered adapters.

## Control Flow
The header does not execute code, but it defines the state machine consumed by `cec-pin.c`: transmit start/data/ack states, receive start/data/ack states, IRQ monitoring state, and low-drive handling. It also declares `cec_pin_start_timer()` and optional error-injection parser/show/query functions.

## Dependencies
It depends on Linux atomic/types support and the public `<media/cec-pin.h>` interface. Optional sections depend on `CONFIG_CEC_PIN_ERROR_INJ`.

## Integration Points
`cec-pin.c` owns the runtime state machine and uses every state/field here. `cec-pin-error-inj.c` reads and writes the error-injection fields. GPIO or other software-pin drivers allocate adapters through the public pin API, which causes this private state to be attached to `struct cec_adapter`.

## Risks
The enum ordering indexes the `states[]` table in `cec-pin.c`; adding or reordering states requires coordinated updates. The pin-event ring buffer and atomic counters are shared between timer/IRQ-like paths and the kthread. Error-injection array sizing depends on `CEC_ERROR_INJ_OP_ANY + 1`, so opcode sentinel changes must preserve bounds.

## Test/Build Signals
Signals include successful builds of `cec-pin.c` with and without error injection, correct state names in debugfs status, no array-index warnings for `states[pin->state]`, and stable monitor-pin event delivery under high edge rates.
