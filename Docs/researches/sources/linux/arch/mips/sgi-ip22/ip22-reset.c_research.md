# Research: sources/linux/arch/mips/sgi-ip22/ip22-reset.c

## Purpose
Handles IP22 front-panel power and reset behavior, including timers, notifiers, and button IRQs. The implementation is organized around entry points like `sgi_machine_power_off`, `sgi_machine_restart`, `sgi_machine_halt`, `power_timeout`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `sgi_machine_power_off`, `sgi_machine_restart`, `sgi_machine_halt`, `power_timeout`, `blink_timeout`, `debounce`, `power_button`, `panel_int`. important local structures include `timer_list`, `notifier_block`. notable register or flag macros include `POWERDOWN_TIMEOUT`, `POWERDOWN_FREQ`, `PANIC_FREQ`, `MACHINE_PANICKED`, `MACHINE_SHUTTING_DOWN`.

## Control Flow
Entry into the file is visible through init hooks such as `subsys_initcall(reboot_setup)`. Initialization typically installs reboot or poweroff hooks, and the terminal path runs only when Linux requests restart, halt, panic recovery, or panel-button initiated shutdown.

## Dependencies
Direct dependencies include `linux/linkage.h`, `linux/init.h`, `linux/rtc/ds1286.h`, `linux/interrupt.h`, `linux/kernel.h`, `linux/sched/signal.h`, `linux/panic_notifier.h`, `linux/pm.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `subsys_initcall(reboot_setup)`.

## Risks
Reset and power paths run rarely and late in failure scenarios, so regressions here often show up as unrecoverable hangs during reboot, halt, or panic handling.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/linkage.h`, `linux/init.h`, `linux/rtc/ds1286.h`, `linux/interrupt.h`, plus init-hook registration through `subsys_initcall(reboot_setup)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
