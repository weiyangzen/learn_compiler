# Research: sources/linux/drivers/hwtracing/coresight/coresight-tpiu.c

## Purpose
This file implements the Arm CoreSight Trace Port Interface Unit (TPIU) as a sink that outputs trace through an external trace port. It registers AMBA and platform variants, manages clocks and runtime PM, and performs formatter flush/stop on disable.

## Important APIs/Data Structures
The driver state is `struct tpiu_drvdata`, containing MMIO base, optional `atclk`, optional `pclk`, CoreSight device, and spinlock. Sink callbacks are `tpiu_enable()` and `tpiu_disable()`, using `tpiu_enable_hw()` and `tpiu_disable_hw()`. Hardware definitions cover TPIU formatter and integration registers, especially `TPIU_FFCR`, `TPIU_FFSR`, `FFCR_FON_MAN`, and `FFCR_STOP_FI`.

## Control Flow
Probe allocates state, initializes clocks, maps MMIO, disables the TPIU to normalize older device state, gets CoreSight platform data, and registers a CoreSight sink of `CORESIGHT_DEV_SUBTYPE_SINK_PORT`. Enable currently only unlocks/locks hardware and increments the CoreSight reference count. Disable decrements the reference count; the last disable writes formatter stop-on-flush, triggers a manual flush, waits for flush completion and formatter stopped status, then locks hardware. Platform and AMBA probes share `__tpiu_probe()`, while runtime PM gates clocks.

## Dependencies
The file depends on CoreSight framework registration, AMBA and platform bus APIs, ACPI matching for platform devices, clock management, runtime PM, MMIO access wrappers, and CoreSight timeout helpers.

## Integration Points
TPIU registers as a CoreSight sink and can terminate paths that output trace externally rather than into system memory. It supports AMBA IDs for legacy and SoC-600 TPIU implementations and an ACPI platform ID `ARMHC979`.

## Risks
`tpiu_enable_hw()` is intentionally empty, so any required port width or formatter setup must be handled elsewhere or added later. Disable assumes formatter flush/stop bits behave as expected; timeout failures are not surfaced through the `int` return beyond the helper side effects. Reference counting under spinlock protects enable/disable, but callers still need balanced CoreSight path operations.

## Test/Build Signals
Build signals include successful AMBA/platform CoreSight compilation with optional ACPI. Runtime signals include TPIU registration, clocks enabling through runtime PM, stable disable during probe, successful formatter flush waits on path teardown, and correct behavior when multiple references enable the same sink.
