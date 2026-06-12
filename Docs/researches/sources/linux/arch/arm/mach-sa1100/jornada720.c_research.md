# Research: sources/linux/arch/arm/mach-sa1100/jornada720.c

## Purpose
This file is the HP Jornada 720 machine-description and board-registration unit. It maps board-specific devices, sets up flash partitions, installs GPIO lookup tables, maps the Epson framebuffer window, and declares the ARM `MACHINE_START` descriptor.

## Important APIs/Data Structures
Key data structures are the `s1d13xxxfb_initregs` register table, platform devices for `sa1111`, `jornada_ssp`, keyboard, touchscreen, and Epson framebuffer, the GPIO lookup tables for PCMCIA and pen-up, the `jornada720_partitions` MTD table, and `jornada720_flash_data`. Important entry points are `jornada720_init()`, `jornada720_map_io()`, `jornada720_set_vpp()`, and `jornada720_mach_init()`.

## Control Flow
At `arch_initcall` time, `jornada720_init()` checks `machine_is_jornada720()`, kicks GPIO20/TUCR to re-drive UART3 clocking, installs GPIO lookup tables, and registers the board devices. Boot-time machine setup later calls `jornada720_map_io()` to map Epson windows and register UARTs, then `jornada720_mach_init()` to register flash using the partition table and VPP callback.

## Dependencies
The file depends on generic SA1100 helpers such as `sa1100_map_io()`, `sa1100_register_uart()`, `sa11x0_register_mtd()`, and `sa11x0_init_late()`. It also depends on `video/s1d13xxxfb`, `sa1111`, the mach IRQ definitions, GPIO lookup infrastructure, and the fixed physical windows documented by HP.

## Integration Points
It is the integration hub for multiple drivers in this subset: `jornada720_ssp.c` is instantiated through `jornada_ssp_device`, `mach/jornada720.h` command users rely on that transport, and flash/XIP-related logic hinges on the CS0 flash resource. The `MACHINE_START` block connects the board into the ARM machine registry.

## Risks
The board setup uses hard-coded addresses and timing-sensitive GPIO toggling based on hardware documentation, so regressions are likely to be hardware-specific and difficult to emulate. The big static display-init table is another risk area because one incorrect register value can break video without a compile-time clue.

## Test/Build Signals
Build signals include successful linking of all referenced platform devices and data structures. Runtime signals are rich: serial console on the expected UARTs, probed SA1111, mapped framebuffer, working keyboard/touch devices, and flash partition visibility with VPP switching.
