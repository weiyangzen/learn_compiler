# Research: sources/linux/include/linux/ptp_clock_kernel.h

## Purpose
Defines the in-kernel Precision Time Protocol hardware clock provider and consumer interface.

## Important APIs/Data Structures
Important types are `struct ptp_clock_request`, `struct ptp_system_timestamp`, `struct ptp_clock_info`, `enum ptp_clock_events`, and `struct ptp_clock_event`. APIs include frequency helpers, `ptp_clock_register()`, `ptp_clock_unregister()`, event notification, index lookup, pin lookup, worker scheduling, virtual clock lookup/conversion, and system timestamp pre/post helpers.

## Control Flow
Drivers fill `ptp_clock_info` callbacks, register a PHC, and notify events. Helper math converts scaled ppm to ppb or adjusts increments. When PTP is disabled, registration returns `NULL`, indexes return `-1`, and operations become stubs. Built-in PTP enables network-core virtual-clock helpers.

## Dependencies
Uses device, PPS, PTP UAPI, timecounter, skbuff, ktime, and system cross timestamp types.

## Integration Points
PHC drivers, network timestamping, PPS, device tree lookup, and virtual PTP clocks rely on this header.

## Risks
Callback contracts around time reads, cross timestamps, pin mux locking, and atomic/non-atomic contexts must be honored. Frequency math must avoid overflow.

## Test/Build Signals
Build with PTP enabled, module, built-in, and disabled; PHC registration, ioctl, event, pin, worker, and timestamp conversion tests provide coverage.
