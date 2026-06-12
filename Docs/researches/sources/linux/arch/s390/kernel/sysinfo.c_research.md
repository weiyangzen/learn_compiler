# Research: sources/linux/arch/s390/kernel/sysinfo.c

## Purpose
- Exposes s390 machine, LPAR, VM, topology, and service-level information through `/proc`, `debugfs`, exported service-level hooks, and delay-loop calibration helpers.

## Important APIs and Data Structures
- `sysinfo_show()`: populates `/proc/sysinfo` by querying STSI levels 1, 2, 3, and 15.
- `register_service_level()` / `unregister_service_level()`: exported APIs for subsystems to publish entries in `/proc/service_levels`.
- `s390_adjust_jiffies()` and `calibrate_delay()`: derive `loops_per_jiffy` from STSI CPU capability data.
- `STSI_FILE(...)` macro family: creates raw debugfs readers that expose individual STSI blocks.

## Control Flow
- `/proc/sysinfo` allocates one page, discovers the highest STSI level via `stsi(NULL,0,0,0)`, then prints machine, topology, CPU, LPAR, and VM data sections conditionally.
- Formatting helpers convert EBCDIC names, preserve STSI-specific capacity quirks, and optionally feed topology data back into `store_topology()` when scheduler-topology support is enabled.
- Service-level proc iteration is list-based under `service_level_sem`; built-in VM reporting issues `QUERY CPLEVEL` through CP commands on z/VM.
- Debugfs initialization creates one file per selected STSI block plus a `topology` symlink to the machine’s supported 15.1.x nesting level.

## Dependencies
- STSI firmware interface, EBCDIC conversion, SCLP/topology helpers, CP command execution, debugfs/procfs/seq_file infrastructure, and kernel FPU helpers.
- Optional `CONFIG_PROC_FS`, `CONFIG_DEBUG_FS`, and scheduler topology configuration gates.

## Integration Points
- Topology inspection shares data with `topology.c` through `store_topology()` and `topology_mnest_limit()`.
- Service-level registration is an exported contract for other s390 subsystems or modules.
- Delay calibration affects generic kernel timing by updating `loops_per_jiffy`.

## Risks
- STSI formats vary by level and machine generation; decoding mistakes produce misleading operator-visible inventory/capacity information.
- `s390_adjust_jiffies()` deliberately uses floating-point operations in-kernel to invert the unusual capability encoding, so bugs here skew timing calibration globally.
- Debugfs raw STSI dumps expose firmware data directly and must match the exact page-sized layout expectations.

## Test/Build Signals
- Runtime signals include readable `/proc/sysinfo`, `/proc/service_levels`, and `debugfs/stsi/*` outputs on supported systems.
- Delay-calibration logs print the derived BogoMIPS preset, providing a coarse sanity check for STSI capability handling.
