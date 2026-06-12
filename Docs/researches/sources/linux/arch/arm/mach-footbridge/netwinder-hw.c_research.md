# Research: sources/linux/arch/arm/mach-footbridge/netwinder-hw.c

## Purpose
- This file implements Footbridge-era board support around ISA, RTC, PIT, PCI, or NetWinder-specific peripheral glue.
- It bridges legacy board wiring into generic Linux platform, PCI, clockevent, and hardware-management frameworks.

## Important APIs/Data Structures
- Key functions include `wb977_open`, `wb977_close`, `wb977_wb`, `wb977_ww`, `nw_gpio_modify_op`, `__gpio_modify_io`, `nw_gpio_modify_io`, `nw_gpio_read`.
- Important local data definitions include `tag`, `reboot_mode`, `netwinder_led`, `led_classdev`, `led_brightness`, `IRDA_IO_BASE`, `GP1_IO_BASE`, `GP2_IO_BASE`, `wb977_device_select`, `wb977_device_disable`.
- Symbols exported to other machine code include `nw_gpio_lock`, `nw_gpio_modify_op`, `nw_gpio_modify_io`, `nw_gpio_read`, `nw_cpld_modify`.

## Control Flow
- The runtime path is organized around helpers such as `wb977_open`, `wb977_close`, and `wb977_wb`, which sequence register setup and then hand off to generic kernel infrastructure.
- Static registration hooks include `DEFINE_RAW_SPINLOCK(nw_gpio_lock)`, `EXPORT_SYMBOL(nw_gpio_lock)`, `EXPORT_SYMBOL(nw_gpio_modify_op)`, `EXPORT_SYMBOL(nw_gpio_modify_io)`, which place the code on early-boot, arch-init, or subsystem-init execution paths.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/module.h>, <linux/ioport.h>, <linux/kernel.h>, <linux/delay.h>, <linux/init.h>, <linux/io.h>, <linux/spinlock.h>, <linux/slab.h>.
- It is coupled to the rest of the `mach-footbridge` directory through local headers, exported symbols, and machine-specific Kconfig/Makefile selections.

## Integration Points
- Other machine files integrate with it through exported helpers like `nw_gpio_lock`, `nw_gpio_modify_op`, `nw_gpio_modify_io`, `nw_gpio_read`.
- Kernel initcall registration is another explicit integration point because it controls when the file's setup runs relative to the rest of the platform.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a ARM Footbridge/NetWinder machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
