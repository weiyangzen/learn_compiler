# Research: sources/linux/arch/mips/pic32/pic32mzda/init.c

## Purpose
This file is the core PIC32MZDA platform initialization entry point. It sets the system type string, loads the device tree, initializes command-line handling and early console/config registers, prepares auxiliary platform data, and populates OF devices.

## Important APIs/data structures
- `get_system_type()`: reports `"PIC32MZDA"`.
- `plat_mem_setup()`: early architecture setup for DT, command line, early console, and config registers.
- `prom_init()`: seeds `arcs_cmdline` from firmware arguments.
- `pic32_init_cmdline()`: concatenates firmware argv strings into the kernel command line.
- `pic32_auxdata_lookup[]`: auxiliary platform data table, currently for PIC32 SDHCI.
- `plat_of_setup()`: `arch_initcall` routine that populates OF devices.

## Control flow
`prom_init()` runs early and builds `arcs_cmdline` from firmware arguments. Later `plat_mem_setup()` fetches the DTB, errors out if none is found, calls `__dt_setup_arch()` so memory and chosen-node information are parsed, prints command-line variants, copies `boot_command_line` back to `arcs_cmdline` when using an external DTB, optionally initializes the early console, and always calls `pic32_config_init()`. At `arch_initcall` time `plat_of_setup()` verifies a populated DT exists, resolves auxiliary data physical addresses in `pic32_of_prepare_platform_data()`, and then calls `of_platform_default_populate()` to instantiate devices.

## Dependencies
- Firmware DT and command-line accessors.
- OF core helpers, OF address translation, and OF platform population.
- PIC32 config and optional early-console helpers.
- SDHCI auxiliary platform-data definition.

## Integration points
- Bridges firmware-provided DT/argv state into the Linux MIPS boot process.
- Supplies PIC32-specific auxiliary data for the SDHCI device through OF population.
- Provides the platform’s `get_system_type()`, `plat_mem_setup()`, and `prom_init()` architecture hooks.

## Risks
- Missing DTB only logs an error and returns from `plat_mem_setup()`, which could allow boot to continue in an unusable state until later failures.
- `pic32_of_prepare_platform_data()` mutates the auxiliary lookup table in place based on live DT probing, so ordering matters.
- External DTB handling rewrites `arcs_cmdline` from `boot_command_line`, which depends on earlier setup remaining correct.

## Test/build signals
- Boot logs printing the found command lines and device ID/version indicate the early setup path executed.
- Successful OF population without panic confirms a valid DT and working auxiliary data resolution.
