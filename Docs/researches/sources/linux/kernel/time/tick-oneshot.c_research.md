# Research: sources/linux/kernel/time/tick-oneshot.c

## Purpose
This file manages high-resolution and dynamic-tick oneshot operation for per-CPU clockevent devices. It programs one-shot events, transitions local tick devices from periodic to oneshot mode, resumes oneshot devices, and initializes high-resolution timer interrupt handling.

## Important APIs/data structures
Key APIs are `tick_program_event()`, `tick_resume_oneshot()`, `tick_setup_oneshot()`, `tick_switch_to_oneshot()`, `tick_oneshot_mode_active()`, and under high-resolution timers `tick_init_highres()`. It operates on per-CPU `struct tick_device` and the active `struct clock_event_device`.

## Control flow
`tick_program_event()` programs the current CPU's clockevent for a deadline, with a special `KTIME_MAX` path that stops the oneshot device and records no next event. If a stopped oneshot device is needed again, it switches back to oneshot before programming. `tick_setup_oneshot()` configures a replacement device with a preserved handler and deadline. `tick_switch_to_oneshot()` validates that the device exists, is functional, and supports oneshot mode, sets the per-CPU tick mode, installs the handler, switches the device, and tells broadcast support to enter oneshot. `tick_init_highres()` uses `hrtimer_interrupt` as the oneshot handler.

## Dependencies
The file depends on clockevents state transitions/programming, per-CPU tick state from `tick-common.c`, hrtimer interrupt handling for high-resolution mode, and broadcast oneshot support from `tick-broadcast.c`.

## Integration points
`tick-common.c` uses these functions during device replacement, resume, and oneshot availability checks. `tick-sched.c` switches to low-resolution NO_HZ via `tick_switch_to_oneshot()` and programs events through `tick_program_event()`. `tick-broadcast.c` is notified whenever the system switches to oneshot broadcast mode.

## Risks
Switching to oneshot without a functional device would break timer interrupts, so validation and diagnostics are important. `KTIME_MAX` stopping must be balanced by later state restoration or the CPU may miss events. Broadcast mode must switch in lockstep with local oneshot mode for C3STOP devices. Handler preservation during replacement must avoid leaving the old device active.

## Test/build signals
Build coverage includes `CONFIG_TICK_ONESHOT` and `CONFIG_HIGH_RES_TIMERS`. Runtime signals include successful high-resolution timer activation, NO_HZ low-resolution oneshot mode, correct resume programming, no missed timer interrupts after `KTIME_MAX` stop/restart, and clockevent diagnostics on unsupported hardware.
