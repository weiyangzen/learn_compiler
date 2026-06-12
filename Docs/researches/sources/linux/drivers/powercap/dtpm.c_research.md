# Research: sources/linux/drivers/powercap/dtpm.c

## Purpose
This file implements the core Dynamic Thermal Power Management powercap hierarchy. It creates virtual and leaf nodes, aggregates power ranges, distributes power limits by child weights, and exposes the hierarchy through the generic powercap framework.

## Important APIs and Data Structures
- Global `pct` is the DTPM powercap control type and `root` is the hierarchy root.
- `struct dtpm` nodes carry power min/max/limit, parent/child links, flags, zone, and optional leaf `dtpm_ops`.
- `constraint_ops` exposes an instantaneous power-limit constraint; time-window ops are unsupported.
- `zone_ops` exposes aggregate current power, max range, and release.
- `dtpm_subsys[]` is included from `dtpm_subsys.h` and supplies CPU/devfreq setup/init/exit hooks.

## Control Flow
`dtpm_create_hierarchy()` registers the `dtpm` powercap control type, obtains a platform hierarchy from OF machine match data, recursively creates virtual nodes or delegates DT leaf setup to subsystems, then initializes subsystems. `dtpm_register()` registers each node as a powercap zone, links it into the parent, updates leaf power from backend ops, and propagates power totals upward. Setting a power limit clamps to node range and recursively distributes the limit to children according to weights; leaf ops enforce the actual limit. `dtpm_destroy_hierarchy()` recursively unregisters nodes, calls subsystem exits, and unregisters the control type.

## Dependencies
The core depends on `linux/dtpm.h`, the powercap framework, OF machine match data, mutex/list infrastructure, and backend subsystem operations compiled through `dtpm_subsys.h`.

## Integration Points
Platform code calls exported `dtpm_create_hierarchy()` and `dtpm_destroy_hierarchy()`. Leaf backends call exported `dtpm_init()`, `dtpm_register()`, `dtpm_unregister()`, and `dtpm_update_power()`. Userspace interacts through the powercap `dtpm` hierarchy.

## Risks
Power limit distribution uses integer weights scaled to 1024, so repeated limit changes can round; boundary cases force min/max to reduce drift. `dtpm_release_zone()` refuses to release nodes with children. If no leaf backend updates power during registration, virtual node power remains derived only from successful children. `dtpm_update_power()` assumes leaf `ops` exist.

## Test and Build Signals
Build requires `CONFIG_DTPM` and matching backend options. Runtime tests should create a hierarchy with virtual and DT nodes, set limits at root and children, verify aggregated power min/max/limit, unregister recursively, test backend setup failures, and verify time-window sysfs operations return unsupported errors.
