# Research: sources/linux/arch/mips/sgi-ip30/ip30-power.c

## Purpose
Installs IP30 restart/power management hooks and connects them to the reboot framework. The implementation is organized around entry points like `ip30_machine_restart`, `ip30_reboot_setup`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `ip30_machine_restart`, `ip30_reboot_setup`.

## Control Flow
Entry into the file is visible through init hooks such as `subsys_initcall(ip30_reboot_setup)`. Initialization typically installs reboot or poweroff hooks, and the terminal path runs only when Linux requests restart, halt, panic recovery, or panel-button initiated shutdown.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/kernel.h`, `linux/module.h`, `linux/sched.h`, `linux/notifier.h`, `linux/delay.h`, `linux/rtc/ds1685.h`, `linux/interrupt.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `subsys_initcall(ip30_reboot_setup)`.

## Risks
Reset and power paths run rarely and late in failure scenarios, so regressions here often show up as unrecoverable hangs during reboot, halt, or panic handling.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/kernel.h`, `linux/module.h`, `linux/sched.h`, plus init-hook registration through `subsys_initcall(ip30_reboot_setup)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
