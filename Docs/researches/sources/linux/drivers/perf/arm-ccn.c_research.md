# Research: sources/linux/drivers/perf/arm-ccn.c

## Purpose
This file implements perf PMU support for Arm CCN-502/504/512 coherent networks. It discovers CCN topology from component regions, exposes node/XP/watchpoint events, programs the debug/trace PMU fabric, handles overflow by IRQ or polling timer, and registers a perf event source.

## Important APIs/Data Structures
- `struct arm_ccn` stores the device, base MMIO, optional IRQ, topology flags, node and XP arrays, DT PMU state, and MN ID.
- `struct arm_ccn_dt` stores DT registers, PMU counters, compare masks, hrtimer, selected CPU, hotplug node, and `struct pmu`.
- `struct arm_ccn_component` represents a discovered node or XP and tracks allocated event sources/watchpoints.
- `struct arm_ccn_pmu_event` describes sysfs event aliases, required type/event/port/VC fields, defaults, and compare-mask presets.
- Config bit macros encode node/XP, type, event, port/bus, VC, direction, and mask selection into perf attributes.

## Control Flow
Module init registers a CPU hotplug state, fills the sysfs event attribute pointer array, and registers the platform driver. Probe maps the CCN register space, checks whether the management node interrupt can be acknowledged, optionally requests the IRQ, walks valid component regions twice to count and initialize topology, then initializes the PMU. PMU init enables the DT block, initializes XP DT controls and predefined compare masks, allocates a PMU ID/name, pins collection to one CPU, sets IRQ affinity or prepares a polling hrtimer, registers hotplug state, and registers the perf PMU.

## Dependencies
The driver depends on platform MMIO/IRQ resources, device tree compatibles `arm,ccn-502`, `arm,ccn-504`, and `arm,ccn-512`, perf PMU APIs, hrtimers for no-IRQ mode, IDA naming, CPU hotplug APIs, and direct CCN register access.

## Integration Points
Perf users configure events through `format`, `events`, `cmp_mask`, and `cpumask` sysfs groups. Events may target MN/HN-I/SBSX watchpoints, HN-F/RN-I/SBAS node PMUs, XP PMU events, XP watchpoints, or the cycle counter. Node watchpoint aliases are translated to the corresponding XP/port before allocation.

## Risks
Topology discovery relies on the component list and node IDs being coherent; invalid or sparse hardware descriptions can affect array sizing. The driver supports operation without interrupts via a polling hrtimer, which trades precision for availability. Event allocation spans DT counters plus per-source PMU event/watchpoint slots, so group feasibility is constrained by both global and local resources. Compare masks are writable sysfs state shared with later watchpoint events.

## Test/Build Signals
Build coverage requires `CONFIG_ARM_CCN` on ARM/ARM64 or COMPILE_TEST. Runtime signals include CCN topology discovery, `ccn` or `ccn_N` event source registration, visible SBAS/SBSX events only when present, functioning IRQ or hrtimer overflow updates, valid count increments for node and watchpoint events, and CPU hotplug migration with IRQ affinity update when applicable.
