# Research: sources/linux/arch/microblaze/kernel/prom.c

## Purpose
Initializes the flattened device tree early enough for MicroBlaze boot and command-line setup.

## Important APIs/Data Structures
The only entry point is `early_init_devtree(void *params)`. It uses `early_init_dt_scan()`, `boot_command_line`, `cmd_line`, and `memblock_allow_resize()`.

## Control Flow
The function logs entry, scans the FDT using both virtual and physical pointers, copies `cmd_line` into `boot_command_line` if the latter is still empty, enables memblock resizing, logs discovered physical memory size, and returns.

## Dependencies
Depends on memblock and generic OF/FDT early-scan support.

## Integration Points
Called from `machine_early_init()` in `setup.c`, before the later `unflatten_device_tree()` and architecture bring-up.

## Risks
If the bootloader-provided or built-in FDT is invalid, all later OF-based setup inherits that failure. The command-line fallback means stale `cmd_line` contents would affect early parameters.

## Test/Build Signals
Runtime signal is the debug logging around FDT scan and physical memory size. Successful later OF initialization depends on this phase.
