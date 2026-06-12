# Research: sources/linux/drivers/reset/reset-socfpga.c

## Purpose
Registers an early reset controller for older Altera/Intel SoCFPGA reset managers and a dummy platform driver to satisfy device-link/probe ordering.

## Important APIs/Data Structures
Uses `struct reset_simple_data` with exported `reset_simple_ops`. `SOCFPGA_NR_BANKS` fixes the controller at 8 banks, or 256 resets.

## Control Flow
`socfpga_reset_init()` scans early matching nodes and calls `a10_reset_init()`. That allocates reset-simple state, maps the OF address resource manually, optionally reads `altr,modrst-offset`, adjusts the base, sets status-active-low, and calls `reset_controller_register()`. A built-in platform driver for `altr,rst-mgr` has an empty probe to bind the DT node later.

## Dependencies
Depends on early OF address translation, raw memory region reservation and ioremap, reset-simple operations, spinlocks, and reset-controller core.

## Integration Points
The early compatible is `altr,rst-mgr`. Newer or regular controllers are handled by `reset-simple.c`, while this file covers reset managers needed before normal device model probing.

## Risks
The early allocation and mapping path is not devm-managed and has limited cleanup on successful registration. A missing `altr,modrst-offset` falls back to `0x10`, which may be wrong for incompatible hardware.

## Test/Build Signals
Build must include the SoCFPGA reset init path. Runtime signals are early boot registration, warning presence or absence for missing offset, and consumer probes no longer being blocked by the dummy platform driver.
