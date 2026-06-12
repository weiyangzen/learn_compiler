# Research: sources/linux/arch/mips/sgi-ip32/ip32-platform.c

## Purpose
Registers IP32 onboard UART, network, audio, button, and RTC platform devices. The implementation is organized around entry points like `uart8250_init`, `meth_devinit`, `sgio2audio_devinit`, `sgio2btns_devinit`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `uart8250_init`, `meth_devinit`, `sgio2audio_devinit`, `sgio2btns_devinit`, `sgio2_rtc_devinit`. important local structures include `plat_serial8250_port`, `platform_device`, `resource`, `ds1685_rtc_platform_data`. notable register or flag macros include `MACEISA_SERIAL1_OFFS`, `MACEISA_SERIAL2_OFFS`, `MACE_PORT`, `MACE_RTC_RES_START`, `MACE_RTC_RES_END`.

## Control Flow
Entry into the file is visible through init hooks such as `device_initcall(uart8250_init)`, `device_initcall(meth_devinit)`, `device_initcall(sgio2audio_devinit)`, `device_initcall(sgio2btns_devinit)`. Initialization creates platform-visible buses or devices, fills in resources or firmware properties, and leaves runtime ownership to the drivers bound against those objects.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/platform_device.h`, `linux/serial_8250.h`, `linux/rtc/ds1685.h`, `asm/ip32/mace.h`, `asm/ip32/ip32_ints.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `device_initcall(uart8250_init)`, `device_initcall(meth_devinit)`, `device_initcall(sgio2audio_devinit)`, `device_initcall(sgio2btns_devinit)`, `device_initcall(sgio2_rtc_devinit)`.

## Risks
Resource or enumeration errors can misdescribe hardware to generic drivers, leading to probe failures or incorrect runtime bindings.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/platform_device.h`, `linux/serial_8250.h`, `linux/rtc/ds1685.h`, plus init-hook registration through `device_initcall(uart8250_init)`, `device_initcall(meth_devinit)`, `device_initcall(sgio2audio_devinit)`, `device_initcall(sgio2btns_devinit)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
