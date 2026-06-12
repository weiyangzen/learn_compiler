# Research: sources/linux/drivers/input/misc/rotary_encoder.c

## Purpose
Generic GPIO rotary encoder driver. It decodes gray or binary-encoded GPIO states into relative or absolute input axis events.

## Important APIs/Data Structures
`struct rotary_encoder` stores input, mutex, step count, axis, relative/absolute mode, rollover, encoding, position, GPIO array, IRQ list, and state-machine fields. It supports `rotary-encoder,steps`, `steps-per-period`, deprecated `half-period`, `rollover`, `encoding`, `relative-axis`, `linux,axis`, and `wakeup-source`.

## Control Flow
Probe reads properties, obtains at least two GPIOs, creates input capabilities, chooses one of three IRQ handlers based on steps-per-period adjusted for GPIO count, requests both-edge threaded IRQs for every GPIO, registers input, and initializes wakeup. IRQ handlers read GPIO state, optionally convert gray code, update direction/armed/stable state, and report relative or absolute events. Suspend/resume enable or disable IRQ wake on all GPIO IRQs when wakeup is allowed.

## Dependencies
Depends on GPIO descriptor arrays, IRQ conversion for GPIOs, platform/OF properties, input core, and PM helpers.

## Integration Points
Used by device-tree nodes compatible with `rotary-encoder`. It can report arbitrary REL or ABS axes, making it reusable for knobs, wheels, and selectors.

## Risks
Invalid or mismatched `steps-per-period` causes wrong direction/counting. Absolute mode with missing `rotary-encoder,steps` yields a zero-sized range. GPIO ordering is semantically important. Mechanical bounce is not debounced beyond state-machine filtering.

## Test/Build Signals
Build requires GPIO/input. Runtime checks are correct clockwise/counter-clockwise events for gray and binary wiring, rollover behavior, relative versus absolute reporting, and wake from suspend.
