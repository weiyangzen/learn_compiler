# Research: sources/linux/arch/sh/boards/mach-dreamcast/rtc.c

## Purpose
This file adapts the board RTC block to the generic Linux RTC framework. It hides the hardware epoch and register layout behind simple get/set callbacks so the rest of the system can treat the clock like a normal rtc device.

## Important APIs/data structures
Key functions include `aica_rtc_gettimeofday`, `aica_rtc_settimeofday`. Notable kernel-facing APIs used here are `platform_device_register`, `arch_initcall`.

## Control flow
This file follows a narrow subsystem-driven flow: initialization registers the hook or device, then later subsystem callbacks perform focused MMIO or GPIO work in response to userspace, driver probes, or hardware events.

## Dependencies
Key header dependencies are `linux/time.h`, `linux/rtc.h`, `linux/io.h`, `linux/platform_device.h`. It also depends on kernel services reached through `platform_device_register`, `arch_initcall`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `aica_time_init`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. These helpers additionally expose user-visible behavior, so off-by-one register programming or epoch mistakes can surface as subtle runtime corruption.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `aica_time_init`.
