# Research: sources/linux/arch/sh/kernel/sh_bios.c

## Purpose
BIOS-call and early console support for SH systems with an SH BIOS interface.

## Important APIs/Data Structures
- Key functions: `sh_bios_call()`, `sh_bios_console_write()`, `sh_bios_gdb_detach()`, `sh_bios_get_node_addr()`, `sh_bios_shutdown()`, `sh_bios_vbr_init()`, `sh_bios_vbr_reload()`, `sh_console_write()`
- Exported symbols: `sh_bios_gdb_detach`, `sh_bios_get_node_addr`

## Control Flow
sh_bios_call() is the raw interface. Higher-level helpers implement console write, GDB detach, node-address lookup, shutdown, and VBR management. setup_early_printk() parses the `earlyprintk` boot parameter and installs the BIOS-backed early console when requested.

## Dependencies
- Included headers indicate dependencies on `linux/module.h`, `linux/console.h`, `linux/tty.h`, `linux/init.h`, `linux/io.h`, `linux/delay.h`, `asm/sh_bios.h`.
- Boot-time parameter parsing is exposed through `earlyprintk` -> `setup_early_printk`.

## Integration Points
Bridges firmware services into Linux console/debug/shutdown paths and exports selected helpers for other SH code that needs BIOS services.

## Risks
Firmware interfaces are often fragile and platform-specific. Early console and VBR handling run at sensitive times, so calling conventions and side effects must stay exact.

## Test/Build Signals
- Build signals are the two GPL exports and early_param registration. Runtime signals are working BIOS-backed early printk, functional BIOS shutdown or debug detach helpers, and correct VBR handoff.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
