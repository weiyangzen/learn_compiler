# Research: sources/linux/arch/mips/sgi-ip32/ip32-reset.c

## Purpose
Implements IP32 restart and staged poweroff behavior, including panic handling. The implementation is organized around entry points like `ip32_poweroff`, `ip32_machine_restart`, `blink_timeout`, `ip32_machine_halt`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `ip32_poweroff`, `ip32_machine_restart`, `blink_timeout`, `ip32_machine_halt`, `power_timeout`, `ip32_prepare_poweroff`, `panic_event`, `ip32_reboot_setup`. important local structures include `timer_list`, `notifier_block`. notable register or flag macros include `POWERDOWN_TIMEOUT`, `POWERDOWN_FREQ`, `PANIC_FREQ`.

## Control Flow
Entry into the file is visible through init hooks such as `subsys_initcall(ip32_reboot_setup)`. Initialization typically installs reboot or poweroff hooks, and the terminal path runs only when Linux requests restart, halt, panic recovery, or panel-button initiated shutdown.

## Dependencies
Direct dependencies include `linux/compiler.h`, `linux/init.h`, `linux/kernel.h`, `linux/module.h`, `linux/panic_notifier.h`, `linux/sched.h`, `linux/sched/signal.h`, `linux/notifier.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `subsys_initcall(ip32_reboot_setup)`.

## Risks
Reset and power paths run rarely and late in failure scenarios, so regressions here often show up as unrecoverable hangs during reboot, halt, or panic handling.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/compiler.h`, `linux/init.h`, `linux/kernel.h`, `linux/module.h`, plus init-hook registration through `subsys_initcall(ip32_reboot_setup)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
