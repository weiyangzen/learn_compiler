# Research: sources/linux/drivers/macintosh/windfarm_smu_controls.c

## Purpose
`windfarm_smu_controls.c` exposes SMU-managed fans as Windfarm control objects. It parses SMU device-tree fan nodes, maps Apple location strings to standard Windfarm names, and sends fan speed commands through the SMU command interface.

## Important APIs/Data Structures
`struct smu_fan_control` stores list linkage, fan type, SMU register/index, cached value, min/max, and embedded `wf_control`. `smu_set_fan()` sends either the newer compact SMU fan command or falls back to the older bitmask command. `smu_fan_ops` implements set/get/min/max/release.

## Control Flow
Module init requires `smu_present()`, locates the OF `smu` node, scans `rpm-fans`/`smu-rpm-fans` and `pwm-fans`, creates a control for each recognized child, and registers it with Windfarm. Set operations clamp values to min/max, cache them, and queue an SMU command. Exit unregisters all controls.

## Dependencies
The driver depends on SMU command APIs, OF tree traversal and properties (`location`, `min-value`, `max-value`, `reg`), Windfarm core, completions, and kernel list management.

## Integration Points
Machine policies consume standardized names including `cpu-rear-fan-*`, `cpu-front-fan-*`, `cpu-pump-*`, `slots-fan`, `drive-bay-fan`, `backside-fan`, `system-fan`, `cpu-fan`, `hard-drive-fan`, and `optical-drive-fan`. The core distributes registration events to those policies.

## Risks
Location matching is a hand-maintained string table and can miss board variants. `smu_fan_get()` returns only the cached setpoint, not a hardware readback. The source subset contains a duplicated `else if (!strcmp(l, "Hard Drive")...)` line, so compile review is needed. Fallback from new to old SMU fan commands is global, affecting all later fan sets.

## Test/Build Signals
Build tests need SMU and OF definitions. Runtime validation should confirm controls are created from both RPM and PWM fan groups, min/max properties are honored, SMU command fallback logs once if needed, and policy modules receive all expected fan names.
