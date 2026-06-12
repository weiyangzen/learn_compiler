# Research: sources/linux/arch/sparc/kernel/reboot.c

## Purpose
This file provides the generic SPARC machine restart, halt, and poweroff hooks for configurations that use PROM-level control directly rather than the SPARC32 AUXIO-specific implementations.

## Important APIs/Data Structures
- Global policy/state: `scons_pwroff`, exported `pm_power_off`.
- Machine hooks: `machine_power_off()`, `machine_halt()`, `machine_restart(char *cmd)`.
- Firmware/global data dependencies: `of_console_device`, `reboot_command`.

## Control Flow
`machine_power_off()` checks whether the PROM console device is serial and whether serial-console poweroff is permitted. If poweroff is allowed, it calls `prom_halt_power_off()` and otherwise falls back to `prom_halt()`. `machine_halt()` always halts through PROM and panics if control returns. `machine_restart()` sanitizes the stored reboot command by trimming a trailing newline, then tries a caller-supplied command, then the configured `reboot_command`, then an empty-string reboot, and panics if all paths return.

## Dependencies
- PROM reboot/halt interfaces from `asm/oplib.h`.
- OF console type queries from `linux/of.h` and `of_console_device` set up by PROM initialization.
- Kernel reboot expectations via the `pm_power_off` symbol.

## Integration Points
`setup.c` exposes `scons_pwroff` and `reboot_command` through sysctl. Platform shutdown paths and generic kernel reboot code call these hooks. The file relies on PROM console discovery in `prom_common.c` and its architecture-specific backends to decide whether serial-console poweroff is allowed.

## Risks
The logic is intentionally simple and firmware-dependent. If `of_console_device` is unset or misidentified, poweroff policy can be wrong. Restart semantics also depend on PROM honoring command strings, so command ordering matters when debugging firmware-specific reboot behavior.

## Test/Build Signals
There are no file-local tests. Build signals include export of `pm_power_off` and references from generic reboot code. Runtime signals are successful halt/restart/poweroff operations and adherence to the serial-console poweroff policy knob.
