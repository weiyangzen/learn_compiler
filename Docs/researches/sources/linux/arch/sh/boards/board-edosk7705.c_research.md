# Research: sources/linux/arch/sh/boards/board-edosk7705.c

## Purpose
Provides minimal board support for the EDOSK7705 by wiring up its SMC91x Ethernet controller and
setting its interrupt line into SH’s masked-interrupt scheme.

## Important APIs/Data Structures
Important pieces are the `SMC_IO*` address macros, `ETHERNET_IRQ`, the `smc91x_platdata`,
`smc91x_res`, `smc91x_dev`, `init_edosk7705_devices()`, and `sh_edosk7705_init_irq()`.

## Control Flow
Initialization is split in two: `sh_edosk7705_init_irq()` converts the Ethernet event code into an
imask IRQ, and the `device_initcall()` registers the SMC91x platform device with memory and IRQ
resources. The machine vector only needs the IRQ initializer because the board file has no extra
clock or setup callback.

## Dependencies
Depends on the SMC91x platform driver, SH interrupt helpers, platform-device registration, and the
event-to-IRQ conversion macros. The board assumes a fixed external bus address and a low-level IRQ
resource.

## Integration Points
Integration is narrow but sufficient for a basic platform: once the board symbol is enabled, generic
network and interrupt code can probe the Ethernet device using the data from this file. It is a
classic early SH board file with very little abstraction.

## Risks
Risks are low-level and hardware-specific: only one IRQ line is configured, and the SMC91x data path
assumes 16-bit access and a one-bit I/O shift. If the underlying CPLD or bus setup changes, the
driver will fail with little help from this file.

## Test/Build Signals
Build signals are the `device_initcall()` and `mv_edosk7705` machine vector. There are no board-
local tests or runtime assertions beyond probe success.
