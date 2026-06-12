# Research: sources/linux/drivers/pps/clients/pps-ktimer.c

## Purpose
This is a debug/testing PPS client that generates a synthetic assert event once per second using a kernel timer.

## Important APIs/Data Structures
It uses global `struct pps_device *pps`, `struct timer_list ktimer`, and static `pps_ktimer_info`. Key functions are `pps_ktimer_init()`, `pps_ktimer_event()`, and `pps_ktimer_exit()`.

## Control Flow
Module init registers a PPS source with assert capture and offset support, initializes the timer, and schedules it for one second later. The timer callback timestamps with `pps_get_ts()`, emits `PPS_CAPTUREASSERT` via `pps_event()`, and re-arms itself for `jiffies + HZ`. Exit synchronously deletes the timer and unregisters the PPS source.

## Dependencies
The file depends on the PPS core, timer API, jiffies, and module init/exit infrastructure.

## Integration Points
It integrates only with LinuxPPS; no external hardware subsystem is involved. Userspace sees it as a normal PPS source called `ktimer`.

## Risks
This is not a precision source because kernel timer latency and scheduling jitter affect event timing. It should be treated as a functional/debug client, not a time reference.

## Test/Build Signals
Build requires `CONFIG_PPS_CLIENT_KTIMER`. Runtime success is a `/dev/ppsN` source producing assert sequence increments roughly once per second.
