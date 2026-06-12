# Research: sources/linux/arch/mips/cobalt/setup.c

## Purpose
- Handles machine identification, reserved I/O-port setup, reboot/halt hook installation, memory discovery from firmware arguments, and early serial console setup for Cobalt boards.

## Important APIs and Data Structures
- `get_system_type()` maps `cobalt_board_id` values to user-visible board strings.
- `cobalt_reserved_resources[]` blocks legacy DMA and keyboard I/O regions that do not exist or are unusable on these machines.
- `plat_mem_setup()` installs restart/halt hooks, sets I/O-port base, enlarges `ioport_resource`, and reserves fixed I/O ranges.
- `prom_init()` extracts memory size and command-line arguments from firmware registers and enables early 8250 printk.

## Control Flow
- `prom_init()` decodes `fw_arg0` into memory size plus argc, concatenates firmware arguments into `arcs_cmdline`, adds the discovered RAM to memblock, and enables early serial output.
- `plat_mem_setup()` then finalizes machine hooks and resource reservations before later subsystems probe devices.

## Dependencies
- Depends on firmware argument conventions, memblock, early serial helpers, and machine reset functions from `reset.c`.

## Integration Points
- Supplies `get_system_type()`, `prom_init()`, and `plat_mem_setup()` hooks consumed by the generic MIPS boot path.

## Risks
- The memory size decode is entirely firmware-driven; bogus bootloader arguments would directly poison memblock setup.
- Reserved I/O assumptions are static and may not cover unusual Super I/O revisions.

## Test/Build Signals
- Signals include correct system-type string, accurate RAM sizing, populated kernel command line, and working early serial output.
