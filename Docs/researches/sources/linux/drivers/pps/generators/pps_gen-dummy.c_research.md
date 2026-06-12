# Research: sources/linux/drivers/pps/generators/pps_gen-dummy.c

## Purpose
This file implements a dummy PPS generator used for testing the PPS generator core. It does not generate a real pulse; it emits missed-pulse events after a random timer delay when enabled.

## Important APIs/Data Structures
The global `pps_gen` stores the registered generator device and `ktimer` schedules synthetic events. `pps_gen_dummy_info` provides `use_system_clock`, `get_time`, and `enable` callbacks. `pps_gen_dummy_get_time()` returns a system time snapshot. `pps_gen_dummy_enable()` starts or stops the timer.

## Control Flow
Module init registers the generator source and initializes the timer. Enabling the generator arms the timer for a random 1-16 second delay. The timer callback calls `pps_gen_event()` with `PPS_GEN_EVENT_MISSEDPULSE`. Disabling or exiting deletes the timer synchronously, and exit unregisters the generator.

## Dependencies
The driver depends on timers, random byte generation, time snapshots, module lifecycle, and PPS generator core APIs.

## Integration Points
The generator appears as a standard `pps-genN` device with generator sysfs and ioctl control. It exercises event delivery, wait queues, and async notification paths in `pps_gen.c`.

## Risks
The dummy generator intentionally does not rearm its timer in the callback, so each enable schedules one future missed-pulse event. It has no module owner in `pps_gen_dummy_info`, unlike some hardware generators. Its behavior is useful only for tests that expect simulated event notification rather than a pulse output.

## Test/Build Signals
Build output is `pps_gen-dummy`. Runtime success is a `pps-genN` device; writing enable starts a timer, and readers waiting for `PPS_GEN_FETCHEVENT` should receive a missed-pulse event after the random delay.
