# Research: sources/linux/arch/arm/mach-rpc/riscpc.c

## Purpose
Defines the main Acorn RiscPC machine descriptor, static platform devices, memory-map setup, tag parsing, and restart behavior.

## Important APIs/Data Structures
- `parse_tag_acorn()` extracts Acorn-specific boot parameters such as VRAM size and MEMC control.
- `rpc_map_io()` installs the machine IO map and pokes initial hardware state.
- `rpc_init()` registers board-level platform devices and I2C board info.
- `rpc_restart()` triggers platform reset through the IOMD and `soft_restart()`.
- Static tables describe the IO map and platform devices for framebuffer, keyboard, serial, IDE, and RTC-like hardware.

## Control Flow
Boot-time tag parsing records machine-specific parameters, `rpc_map_io()` establishes the MMIO mappings, `rpc_init_irq()` and `ioc_timer_init()` are supplied through the machine descriptor, and `rpc_init()` registers the static devices. Restart uses a direct IOMD write before dropping into the generic ARM restart path.

## Dependencies
Depends on Acorn hardware headers, static platform-device APIs, ARM machine-descriptor infrastructure, tag parsing, and the local IRQ/time support files.

## Integration Points
This file is the top-level machine registration for RiscPC and ties together `irq.c`, `time.c`, the framebuffer, serial, IDE, and I2C subsystems.

## Risks
It is old-style board support with static resources and ATAG assumptions. Changes in resource tables or tag interpretation can break early boot or misconfigure built-in devices.

## Test/Build Signals
Signals include successful machine match, IO mapping, platform-device registration, and working restart behavior on RiscPC hardware.
