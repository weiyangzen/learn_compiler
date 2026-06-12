# Research: sources/linux/arch/um/drivers/rtc.h

## Purpose
Shared declarations for the UML fake RTC implementation.

## Important APIs/data structures
Declares the host-half lifecycle and alarm helpers `uml_rtc_start`, `uml_rtc_enable_alarm`, `uml_rtc_disable_alarm`, `uml_rtc_stop`, and `uml_rtc_send_timetravel_alarm`.

## Control flow
Kernel-side RTC class callbacks in `rtc_kern.c` call these functions to set up or tear down the host-side alarm source.

## Dependencies
Implemented by `rtc_user.c` and consumed by `rtc_kern.c`.

## Integration points
This is the interface between the generic Linux RTC class frontend and UML's fd-backed alarm machinery.

## Risks
Small interface but sensitive semantics around time-travel vs normal mode.

## Test/build signals
Signals are successful RTC registration and wake alarms firing in both normal and time-travel modes.
