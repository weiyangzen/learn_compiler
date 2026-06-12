# Research: sources/linux/drivers/pps/Kconfig

## Purpose
This Kconfig file defines the top-level LinuxPPS subsystem configuration. It enables Pulse Per Second support, optional debug logging, optional kernel NTP consumer integration, and includes PPS client and generator menus.

## Important APIs/Data Structures
The relevant symbols are `PPS`, `PPS_DEBUG`, and `NTP_PPS`. `PPS` controls the core module `pps_core.ko`; `PPS_DEBUG` adds `-DDEBUG` through the Makefile; `NTP_PPS` enables the in-kernel hardpps consumer support implemented in `kc.c`.

## Control Flow
Configuration starts with `menuconfig PPS`. When enabled, the submenu exposes debugging, NTP consumer support, and sources the clients and generators Kconfig files. `NTP_PPS` depends on `!NO_HZ_COMMON`, reflecting a limitation with tickless systems.

## Dependencies
This file depends only on Kconfig relationships, but it indirectly governs the PPS core, client, generator, TTY, parport, GPIO, and NTP timekeeping code compiled elsewhere.

## Integration Points
The file integrates the PPS subsystem into the kernel configuration tree and delegates source-specific choices to `drivers/pps/clients/Kconfig` and generator choices to `drivers/pps/generators/Kconfig`.

## Risks
Misconfigured dependencies could expose unsupported kernel consumer mode on incompatible timekeeping configurations. Leaving `PPS` disabled prevents all nested clients/generators from becoming useful even if their symbols are selected elsewhere.

## Test/Build Signals
Expected build signals are `CONFIG_PPS`, optional `CONFIG_PPS_DEBUG`, and optional `CONFIG_NTP_PPS`. Module output should include `pps_core.ko` when built as a module.
