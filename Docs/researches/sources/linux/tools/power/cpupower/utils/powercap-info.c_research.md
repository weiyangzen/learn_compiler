# Research: sources/linux/tools/power/cpupower/utils/powercap-info.c

## Purpose
This file implements `cpupower powercap-info`, a read-only command that reports the active powercap driver and RAPL powercap zone hierarchy.

## Important APIs/Data Structures
The command entry is `cmd_cap_info`; `cmd_cap_set` is present but a no-op. `powercap_print_one_zone` formats one `struct powercap_zone`, using `tree_depth`, `name`, `has_power_uw`, `has_energy_uj`, and `powercap_zone_get_enabled`. `powercap_show` coordinates driver detection, global enabled state, tree initialization, and walking.

## Control Flow
Option parsing currently accepts `--all` and stores it in `powercap_show_all`, but the flag does not change output. The command then calls `powercap_show`, which prints the driver, checks whether powercapping is enabled, initializes zones, and walks the tree with `powercap_print_one_zone` to print indentation, enabled state, and available monitoring units.

## Dependencies
It depends on `powercap.h`, cpupower helper gettext macros, getopt, and the sysfs-backed powercap implementation in `powercap.c`.

## Integration Points
`cpupower.c` dispatches `powercap-info` to this command. It shares powercap tree discovery with the RAPL monitor.

## Risks
The command ignores the return value from `powercap_show` and always returns 0, so callers cannot rely on exit status for missing or disabled powercap. `--all` is parsed but unused. The text says energy in micro Joules as “Power can be monitored,” which is semantically imprecise. The zone tree is not freed.

## Test/Build Signals
Runtime smoke tests include `cpupower powercap-info` on systems with no powercap driver, disabled powercap, enabled RAPL, and zones with/without power or energy files. Exit-code behavior should be explicitly tested if scripts depend on it.
