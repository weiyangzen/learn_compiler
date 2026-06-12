# Research: sources/linux/arch/arm/mach-s3c/s3c64xx.c

## Purpose
NOTE: Code in this file is not used when booting with Device Tree support.

## Important APIs/Data Structures
- functions: s3c64xx_set_xtal_freq, s3c64xx_set_xusbxti_freq, s3c64xx_init_uarts, s3c64xx_set_timer_source, s3c64xx_timer_init, s3c64xx_init_io, s3c64xx_dev_init, s3c64xx_init_irq
- data structures: cpu_table, map_desc, device, samsung_pwm_variant, irq_chip
- enums: s3c64xx_timer_mode
- static tables/arrays: name_s3c6410, timer_irqs
- macros/constants: UART_OFFS, IRQ_VIC0_RESUME, IRQ_VIC1_RESUME, eint_offset, eint_irq_to_bit

## Control Flow
The main callable path is organized around s3c64xx_set_xtal_freq, s3c64xx_set_xusbxti_freq, s3c64xx_init_uarts, s3c64xx_set_timer_source, s3c64xx_timer_init. Registration hooks such as s3c64xx_dev_init, s3c64xx_init_irq_eint connect the file into kernel init or machine-description dispatch. Initialization first establishes static MMIO mappings and only then performs SoC identification or peripheral registration against those virtual addresses. Most state transitions are explicit MMIO read/modify/write sequences over controller registers rather than indirect helper APIs.

## Dependencies
- include dependencies: <linux/kernel.h>, <linux/init.h>, <linux/module.h>, <linux/interrupt.h>, <linux/ioport.h>, <linux/serial_core.h>, <linux/serial_s3c.h>, <linux/of.h>, <linux/platform_device.h>, <linux/reboot.h>, <linux/io.h>, <linux/clk/samsung.h>
- relies on Linux MMIO accessors and SoC virtual/physical address macros
- depends on the platform bus and static device registration model

## Integration Points
- init or machine hooks: s3c64xx_dev_init, s3c64xx_init_irq_eint
- feeds Samsung serial configuration into the shared S3C24xx UART registration path
- links local timer metadata into the Samsung PWM clocksource/clockevent framework

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- Register save/restore order matters; mismatched sequencing can leave clocks, wake masks, or interrupt controllers in a partially restored state.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- Early failures usually show up as boot hangs, bad register reads, or peripheral probe errors because this code sits near MMIO setup.
