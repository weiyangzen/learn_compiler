# Research: sources/linux/arch/arc/kernel/perf_event.c

## Purpose
Implements ARC PMU discovery, event mapping, counter management, overflow handling, and perf sysfs exposure.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Probe reads hardware PMU and condition BCRs, maps symbolic event names to hardware indices, allocates dynamic sysfs event attributes, and registers a `pmu` instance. Runtime code assigns counters, programs periods and filters, snapshots counts, handles overflow interrupts on ARCv2, and supplies kernel/user callchains.

## Dependencies
- Includes: <linux/errno.h>, <linux/interrupt.h>, <linux/module.h>, <linux/of.h>, <linux/perf_event.h>, <linux/platform_device.h>, <asm/arcregs.h>, <asm/stacktrace.h>

## Integration Points
Integrates with the generic perf subsystem, the ARC unwinder for callchains, and device-tree PMU descriptions.

## Risks
Counter programming depends on ARC PMU quirks, variable condition indices, and per-CPU interrupt setup. Sampling correctness hinges on precise period reload and interrupt-ack behavior.

## Test/Build Signals
Built under `CONFIG_PERF_EVENTS`; validated by perf enumeration, counting, and sampling on PMU-capable ARC systems.
