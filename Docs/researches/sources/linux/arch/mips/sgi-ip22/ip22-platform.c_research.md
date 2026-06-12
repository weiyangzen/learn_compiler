# Research: sources/linux/arch/mips/sgi-ip22/ip22-platform.c

## Purpose
Registers IP22 onboard peripherals as platform devices with Linux-visible resources. The implementation is organized around entry points like `sgiwd93_devinit`, `sgiseeq_devinit`, `sgi_hal2_devinit`, `sgi_button_devinit`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `sgiwd93_devinit`, `sgiseeq_devinit`, `sgi_hal2_devinit`, `sgi_button_devinit`, `sgi_ds1286_devinit`, `sgi_zilog_devinit`. important local structures include `resource`, `sgiwd93_platform_data`, `platform_device`, `sgiseeq_platform_data`. notable register or flag macros include `EADDR_NVOFS`, `SGI_ZILOG_BASE`.

## Control Flow
Entry into the file is visible through init hooks such as `device_initcall(sgiwd93_devinit)`, `device_initcall(sgiseeq_devinit)`, `device_initcall(sgi_hal2_devinit)`, `device_initcall(sgi_button_devinit)`. Initialization creates platform-visible buses or devices, fills in resources or firmware properties, and leaves runtime ownership to the drivers bound against those objects.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/if_ether.h`, `linux/kernel.h`, `linux/platform_device.h`, `linux/dma-mapping.h`, `asm/paccess.h`, `asm/sgi/ip22.h`, `asm/sgi/hpc3.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `device_initcall(sgiwd93_devinit)`, `device_initcall(sgiseeq_devinit)`, `device_initcall(sgi_hal2_devinit)`, `device_initcall(sgi_button_devinit)`, `device_initcall(sgi_ds1286_devinit)`.

## Risks
Resource or enumeration errors can misdescribe hardware to generic drivers, leading to probe failures or incorrect runtime bindings.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/if_ether.h`, `linux/kernel.h`, `linux/platform_device.h`, plus init-hook registration through `device_initcall(sgiwd93_devinit)`, `device_initcall(sgiseeq_devinit)`, `device_initcall(sgi_hal2_devinit)`, `device_initcall(sgi_button_devinit)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
