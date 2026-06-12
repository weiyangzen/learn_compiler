# Research: sources/linux/samples/livepatch/livepatch-callbacks-busymod.c

## Purpose

Support module for livepatch callback demos that can keep a patch target function busy for a configurable time.

## Important APIs and Data Structures

Uses `sleep_secs` module parameter, `DECLARE_DELAYED_WORK`, `schedule_delayed_work()`, `cancel_delayed_work_sync()`, `msleep()`, and module init/exit.

## Control Flow

Init schedules delayed work immediately. The work function logs, sleeps for `sleep_secs`, and logs exit. Exit synchronously cancels the work.

## Dependencies

Depends on workqueues, sleep/delay APIs, module parameters, and logging.

## Integration Points

Targeted by `livepatch-callbacks-demo.c`, which patches `busymod_work_func`; used to demonstrate livepatch transition behavior while a target function is active.

## Risks

Long sleep values intentionally stall patch transitions; the module is not meant as a standalone feature; synchronous cancel can wait for the sleeping work to finish.

## Test and Build Signals

Build with livepatch samples. Runtime signals are work logs, livepatch demo callbacks involving this module, and observable transition delays with nonzero `sleep_secs`.
