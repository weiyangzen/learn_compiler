# Research: sources/linux/tools/power/cpupower/lib/powercap.h

## Purpose
This header defines the cpupower powercap/RAPL interface used by the cpupower command layer and the RAPL idle monitor. It centralizes sysfs paths, hierarchy limits, line/path lengths, the zone tree structure, and the exported accessor prototypes.

## Important APIs/Data Structures
`struct powercap_zone` stores a display `name`, sysfs-relative `sys_name`, tree depth, parent pointer, fixed-size children array, and two capability bits: `has_power_uw` and `has_energy_uj`. Exported APIs cover hierarchy creation/walking, global and per-zone enabled status, driver detection, and reading energy/power counters plus their maximum ranges.

## Control Flow
The header has no executable flow, but it defines the contract implemented by `powercap.c`: callers initialize a root tree with `powercap_init_zones`, optionally traverse it with `powercap_walk_zones`, and use the per-zone getters after capability bits indicate which sysfs files are present.

## Dependencies
It includes `<stdint.h>` for `uint64_t` counter values. Its constants bind callers to `/sys/devices/virtual/powercap`, `/sys/devices/virtual/powercap/intel-rapl`, ten child zones, ten depth levels, 4096-byte line buffers, and 255-byte sysfs path buffers.

## Integration Points
`powercap.c` implements these declarations. `powercap-info.c` prints the discovered hierarchy through them, and `idle_monitor/rapl_monitor.c` uses the same zone data as monitor state. The API sits beside libcpupower but is more specialized than generic cpufreq/cpuidle interfaces.

## Risks
The constants expose fixed limits that can truncate future or nonstandard powercap topologies. The header name guard still says `CPUPOWER_RAPL`, reflecting the Intel RAPL-specific implementation despite the generic powercap file names. The setter prototypes imply write support, but the corresponding implementations are currently no-ops.

## Test/Build Signals
A build should validate that all users include this header without duplicate type definitions and that `uint64_t` values are consistently used for sysfs counters. Runtime validation is indirect through `powercap-info` and the RAPL monitor on systems with and without intel-rapl.
