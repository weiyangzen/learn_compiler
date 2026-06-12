# Research: sources/linux/arch/mips/sibyte/swarm/platform.c

## Purpose
Registers platform devices and resource descriptions for the board support code in `sources/linux/arch/mips/sibyte/swarm/platform.c`.

## Important APIs/Data Structures
- function `swarm_pata_init()` calling `ioremap, __raw_readq, R_IO_EXT_REG`
- function `sb1250_device_init()` calling `platform_add_devices`
- macro `DRV_NAME`
- macro `SWARM_IDE_SHIFT`
- macro `SWARM_IDE_BASE`
- macro `SWARM_IDE_CTRL`
- macro `sb1250_dev_struct`

## Control Flow
- Top-level execution visible in this file follows the function order: `swarm_pata_init()` -> `ioremap, __raw_readq, R_IO_EXT_REG, iounmap`; `sb1250_device_init()` -> `platform_add_devices`.
- Registration hooks connect the file into boot/runtime via `device_initcall(swarm_pata_init)`; `device_initcall(sb1250_device_init)`.

## Dependencies
- Included headers: `linux/err.h`, `linux/kernel.h`, `linux/init.h`, `linux/io.h`, `linux/platform_device.h`, `linux/ata_platform.h`, `asm/sibyte/board.h`, `asm/sibyte/sb1250_genbus.h`, `asm/sibyte/sb1250_regs.h`.
- Subsystem dependencies are visible through calls such as `ioremap`, `__raw_readq`, `platform_device_register`, `platform_add_devices`.

## Integration Points
- Kernel hook: `device_initcall(swarm_pata_init)`.
- Kernel hook: `device_initcall(sb1250_device_init)`.
- Publishes platform devices for later driver binding.
- Publishes arrays of platform devices for later driver binding.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- The file participates in boot-time execution through initcall hooks, so successful early boot on the target platform is a key integration signal.
