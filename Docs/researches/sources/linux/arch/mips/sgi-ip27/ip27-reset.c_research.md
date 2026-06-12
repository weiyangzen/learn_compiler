# Research: sources/linux/arch/mips/sgi-ip27/ip27-reset.c

## Purpose
Provides machine-specific support code for the sgi-ip27 platform. The implementation is organized around entry points like `ip27_machine_restart`, `ip27_machine_halt`, `ip27_machine_power_off`, `ip27_reboot_setup`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `ip27_machine_restart`, `ip27_machine_halt`, `ip27_machine_power_off`, `ip27_reboot_setup`. notable register or flag macros include `noreturn`.

## Control Flow
Initialization typically installs reboot or poweroff hooks, and the terminal path runs only when Linux requests restart, halt, panic recovery, or panel-button initiated shutdown.

## Dependencies
Direct dependencies include `linux/compiler.h`, `linux/kernel.h`, `linux/sched.h`, `linux/timer.h`, `linux/smp.h`, `linux/mmzone.h`, `linux/nodemask.h`, `linux/pm.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
Reset and power paths run rarely and late in failure scenarios, so regressions here often show up as unrecoverable hangs during reboot, halt, or panic handling.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/compiler.h`, `linux/kernel.h`, `linux/sched.h`, `linux/timer.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
