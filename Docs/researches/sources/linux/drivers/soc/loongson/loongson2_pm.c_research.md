# Research: sources/linux/drivers/soc/loongson/loongson2_pm.c

## Purpose
This file implements Loongson-2 power management controller support. It handles power-button IRQ reporting, wake status clearing, suspend-to-RAM entry through firmware hooks, wake IRQ setup, and child device population.

## Important APIs and Data Structures
The global `struct loongson2_pm` stores the mapped PM base, input device, and suspended flag. PM helpers access PM1 and GPE registers, clear status, enable PM IRQs, and define `platform_suspend_ops`. The power button is represented as an input device reporting `KEY_POWER`.

## Control Flow
Probe maps the PM controller, obtains the IRQ, optionally reads `loongson,suspend-address` into `loongson_sysconf.suspend_addr`, initializes the power button input device and wake IRQ, requests the shared PM IRQ, enables interrupts, clears pending status, installs suspend ops when a suspend address is available, and populates child devices. The IRQ handler reports a power-button press when not suspended, then clears status. Suspend enter clears status, calls LoongArch suspend/resume helpers, reenables interrupts, and marks firmware resume state.

## Dependencies
The driver depends on LoongArch suspend helpers, OF/platform APIs, input core built in, PM wake IRQ APIs, interrupts, and `asm/bootinfo.h`/`asm/suspend.h`. It matches `loongson,ls2k0500-pmc`.

## Integration Points
It integrates with kernel input for power-button events, the suspend core through `suspend_set_ops`, wake IRQ management, firmware suspend address configuration, and child nodes for reboot or poweroff support.

## Risks
The power button allocation checks `if (!dev)` instead of checking the allocated `button`, which is a likely bug if allocation fails. Global singleton state prevents multiple instances. If `loongson,suspend-address` is missing, S3 support is skipped but probe continues. IRQ handling suppresses button reports while suspended.

## Test and Build Signals
Build with `CONFIG_LOONGSON2_PM`. Runtime signals include successful input device registration, PM IRQ request, power-button key events, status registers being cleared after IRQ, suspend ops installed only when a suspend address is present, and child population success or a clear warning.
