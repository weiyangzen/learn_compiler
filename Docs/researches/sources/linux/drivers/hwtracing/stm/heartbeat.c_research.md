# Research: sources/linux/drivers/hwtracing/stm/heartbeat.c

## Purpose
This file implements periodic heartbeat STM source devices for testing and trace liveness.

## Important APIs/data structures
`struct stm_heartbeat` embeds `struct stm_source_data`, an `hrtimer`, and an `active` flag. Module parameters are `nr_devs` and `interval_ms`.

## Control flow
Module init validates `nr_devs`, allocates names like `heartbeat.N`, initializes one-channel STM sources and high-resolution timers, and registers each source. On link, the source marks itself active and starts the timer. The timer writes a static heartbeat string through `stm_source_write()` and forwards itself while active. Unlink clears active and cancels the timer. Exit unregisters sources and frees names.

## Dependencies
The file depends on STM source APIs, high-resolution timers, module parameters, and kernel time conversion helpers.

## Integration points
The source devices link to STM devices through STM core sysfs. Their repeated writes exercise policy allocation, protocol framing, and transport liveness.

## Risks
Very small intervals can create frequent STM writes. Timer callbacks must not race with unlink; the active flag plus `hrtimer_cancel()` controls this. Negative or excessive `nr_devs` is rejected.

## Test/build signals
Runtime signals include `heartbeat.N` source devices, link-triggered periodic trace messages, and timer cancellation on unlink/unload.
