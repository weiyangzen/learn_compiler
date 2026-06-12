# Research: sources/linux/arch/mips/alchemy/devboards/platform.c

## Purpose
This file provides shared board-platform helpers for DB/PB1xxx systems: early console output, power-off/reset hooks, RTC device registration, and helper routines that synthesize platform devices for PCMCIA sockets and NOR flash mappings.

## Important APIs/Data Structures
- `prom_putchar()` chooses the UART base for early character output.
- `db1x_late_setup()` installs `pm_power_off`, `_machine_halt`, and `_machine_restart`, then registers the `rtc-au1xxx` platform device.
- `db1x_register_pcmcia_socket()` dynamically allocates a platform device with resource entries for attr/mem/io and card-detect IRQs.
- `db1x_register_norflash()` constructs a `physmap-flash` platform device and a fixed partition table tailored to DB/PB boards.

## Control Flow
`db1x_late_setup()` runs as a `device_initcall` and populates machine power hooks if they are not already assigned. Power-off and reset both drive BCSR registers directly. Board-specific setup code later calls `db1x_register_pcmcia_socket()` one or more times to instantiate socket devices with the right address windows and optional eject/status-change IRQs. NOR flash registration allocates partition, resource, and platform-data structures, computes a partition layout that accounts for YAMON and swapboot wiring, and registers a `physmap-flash` device.

## Dependencies
- Generic platform-device, MTD physmap, and PM infrastructure.
- Alchemy UART and CPU wait helpers.
- BCSR register definitions and board PROM support.

## Integration Points
Board files such as `db1000.c`, `db1200.c`, `db1300.c`, and `db1550.c` call the PCMCIA and NOR helpers instead of duplicating resource construction. Early debug output and machine power hooks from this file are globally visible to the rest of the architecture.

## Risks
- The NOR partition table is policy-heavy and assumes the YAMON bootloader layout and flash-end address.
- Helper allocation failures propagate as registration failures, so low-memory boot scenarios could lose socket or flash devices.
- The power-off/reset implementations depend entirely on board CPLD semantics.

## Test/Build Signals
- Runtime signals include working early printk, presence of the RTC device, correct flash partitions, and functioning PCMCIA sockets.
- Power-off and restart behavior are the most visible board-level checks for the machine hooks.
